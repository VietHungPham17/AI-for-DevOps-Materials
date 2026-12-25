# Lab & Quiz: Hạ tầng LLM và MLOps

[Bản PDF](01-02-llm-mlops-lab-quiz.pdf) | [Mục lục Module](../README.md)

Module 5, Bài 01 và 02. Ba lab trên runbook-ai và 14 câu trắc nghiệm.

**Cần có:** Python 3.10 trở lên và một terminal (macOS, Linux hoặc WSL). Chỉ dùng thư viện chuẩn: không cần Docker, cloud, GPU, API key hay package nào.

> [!IMPORTANT]
> Embedding và "mô hình" trả lời trong lab đều là **bản giả xác định**: vector sinh từ việc băm từ, câu trả lời là đoạn văn khớp nhất. Điểm số chỉ cho thấy cơ chế, không nói gì về model thật.

Ba lab đặt cạnh nhau trong cùng một thư mục làm việc. Lab 2 và Lab 3 chép lại vài file của Lab 1.

## Lab 1: Ước lượng bộ nhớ, dựng RAG và chấm truy xuất

**Mục tiêu:** biết bộ nhớ GPU đi đâu, chạy đủ hai luồng nạp và hỏi, và chọn cách cắt đoạn bằng số đo.

```bash
mkdir -p m5-lab1 && cd m5-lab1
```

Tạo năm file sau.

`docs.py`

```python
"""Bộ runbook mẫu của runbook-ai. Mỗi tài liệu có đội sở hữu để lọc quyền."""
DOCS = {
    "queue-backlog": ("platform", """
Hàng đợi runbook:jobs dài ra khi worker xử lý chậm hơn tốc độ tải lên.
Kiểm tra số worker đang chạy và thời gian gọi dịch vụ embedding.
Nếu dịch vụ embedding chậm, chuyển sang dịch vụ dự phòng rồi mới tăng số worker.
Không xoá hàng đợi vì tài liệu trong đó sẽ kẹt ở trạng thái pending.
"""),
    "worker-crash": ("platform", """
Worker chết liên tục thường do hết bộ nhớ khi cắt đoạn tài liệu quá lớn.
Xem lý do dừng của pod, tìm OOMKilled trong mô tả pod.
Giảm kích thước lô xử lý, sau đó đưa job trong runbook:processing về lại hàng đợi.
"""),
    "db-connections": ("platform", """
PostgreSQL báo too many connections khi api mở kết nối mà không trả về pool.
Đếm kết nối theo ứng dụng trong pg_stat_activity.
Hạ kích thước pool của api và khởi động lại từng pod một.
"""),
    "upload-pdf": ("support", """
Tải lên PDF thất bại khi tệp là ảnh quét không có lớp chữ.
Người dùng cần chạy OCR trước khi tải lên.
Giới hạn kích thước tệp là 10 MB, tệp lớn hơn bị từ chối với mã 413.
"""),
    "rotate-secret": ("security", """
Đổi khoá gọi dịch vụ mô hình theo chu kỳ mỗi quý hoặc ngay khi nghi bị lộ.
Tạo khoá mới trong secret manager, cập nhật phiên bản secret, rồi khởi động lại api và worker.
Thu hồi khoá cũ sau khi log không còn request nào dùng nó.
"""),
}
```

`golden.py`

```python
"""Bộ câu hỏi chuẩn (golden set): câu hỏi, tài liệu đúng, cụm chữ phải lấy được.
Tài liệu None nghĩa là trong kho không có câu trả lời, hệ thống phải từ chối."""
GOLDEN = [
    ("Hàng đợi dài ra, kiểm tra gì trước?", "queue-backlog", "số worker đang chạy"),
    ("Embedding chậm thì làm gì với worker?", "queue-backlog", "dự phòng"),
    ("Có nên xoá hàng đợi không?", "queue-backlog", "kẹt ở trạng thái pending"),
    ("Pod worker bị OOMKilled thì xử lý thế nào?", "worker-crash", "kích thước lô"),
    ("Đếm kết nối PostgreSQL ở đâu?", "db-connections", "pg_stat_activity"),
    ("PDF ảnh quét tải lên lỗi vì sao?", "upload-pdf", "OCR"),
    ("Tệp lớn quá bị trả mã gì?", "upload-pdf", "413"),
    ("Nghi lộ khoá mô hình, thu hồi khoá cũ khi nào?", "rotate-secret", "không còn request"),
    ("Lịch nghỉ lễ của đội trực ở đâu?", None, None),
    ("Cách cấu hình VPN cho máy mới?", None, None),
]
```

`rag.py`

```python
"""RAG thu nhỏ: cắt đoạn, embed, lưu SQLite, tìm cosine, trả lời kèm nguồn.
Embedding và "mô hình" trả lời đều là BẢN GIẢ xác định, chỉ để học cơ chế."""
import argparse
import hashlib
import json
import math
import re
import sqlite3
import sys

from docs import DOCS

STOP = set("""là gì thì làm thế nào khi cho của và có không ở đâu với các một
trong sẽ được bị vì sao cần nên rồi mới đã hay do ra vào về đó này""".split())


def words(text):
    return [w for w in re.findall(r"\w+", text.lower()) if w not in STOP]


def embed(text, dim):
    """Băm từng từ và từng cặp từ liền nhau vào một vector `dim` chiều."""
    w = words(text)
    vec = [0.0] * dim
    for token in w + [a + " " + b for a, b in zip(w, w[1:])]:
        n = int.from_bytes(hashlib.sha256(token.encode()).digest()[:8], "big")
        vec[n % dim] += 1.0 if (n >> 62) & 1 else -1.0
    norm = math.sqrt(sum(x * x for x in vec)) or 1.0
    return [x / norm for x in vec]


def chunk(text, size, overlap):
    if not 0 <= overlap < size:
        raise ValueError("cần 0 <= overlap < size")
    w = text.split()
    step = size - overlap
    return [" ".join(w[i:i + size]) for i in range(0, max(len(w) - overlap, 1), step)]


def build(db, size=40, overlap=10, dim=256, docs=DOCS):
    con = sqlite3.connect(db)
    con.executescript("""
        DROP TABLE IF EXISTS meta; DROP TABLE IF EXISTS chunks;
        CREATE TABLE meta(size INT, overlap INT, dim INT);
        CREATE TABLE chunks(doc TEXT, team TEXT, ord INT, body TEXT, vec TEXT);
    """)
    con.execute("INSERT INTO meta VALUES (?,?,?)", (size, overlap, dim))
    for name, (team, text) in docs.items():
        for i, body in enumerate(chunk(text, size, overlap)):
            con.execute("INSERT INTO chunks VALUES (?,?,?,?,?)",
                        (name, team, i, body, json.dumps(embed(body, dim))))
    con.commit()
    return con


def meta(con):
    return dict(zip(("size", "overlap", "dim"),
                    con.execute("SELECT * FROM meta").fetchone()))


def search(con, question, k=3, dim=256, team=None):
    stored = meta(con)["dim"]
    if stored != dim:
        raise ValueError(f"index có {stored} chiều, mô hình embedding cho {dim} chiều: "
                         "phải embed lại toàn bộ tài liệu")
    q = embed(question, dim)
    sql = "SELECT doc, ord, body, vec FROM chunks"
    rows = con.execute(sql + " WHERE team = ?", (team,)) if team else con.execute(sql)
    hits = [(sum(a * b for a, b in zip(q, json.loads(v))), d, o, body)
            for d, o, body, v in rows]
    return sorted(hits, key=lambda h: (-h[0], h[1], h[2]))[:k]


def answer(hits, min_score, cite=True):
    """Bản giả của mô hình: trích đoạn khớp nhất, hoặc nhận là không biết."""
    if not hits or hits[0][0] < min_score:
        return "Không tìm thấy trong tài liệu."
    _, doc, order, body = hits[0]
    return body + (f" [nguồn: {doc}#{order}]" if cite else "")


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("cmd", choices=["index", "ask"])
    ap.add_argument("question", nargs="?")
    ap.add_argument("--db", default="index.db")
    ap.add_argument("--size", type=int, default=40)
    ap.add_argument("--overlap", type=int, default=10)
    ap.add_argument("--dim", type=int, default=256)
    ap.add_argument("-k", type=int, default=3)
    ap.add_argument("--min-score", type=float, default=0.12)
    ap.add_argument("--team")
    a = ap.parse_args()
    if a.cmd == "index":
        con = build(a.db, a.size, a.overlap, a.dim)
        n = con.execute("SELECT count(*) FROM chunks").fetchone()[0]
        print(f"đã ghi {n} đoạn, {a.dim} chiều, size={a.size}, overlap={a.overlap}")
        return
    try:
        hits = search(sqlite3.connect(a.db), a.question, a.k, a.dim, a.team)
    except (ValueError, sqlite3.OperationalError) as e:
        sys.exit(f"LỖI: {e}")
    for score, doc, order, _ in hits:
        print(f"{score:.3f}  {doc}#{order}")
    print("->", answer(hits, a.min_score))


if __name__ == "__main__":
    main()
```

`eval.py`

```python
"""Chấm truy xuất trên golden set với nhiều cách cắt đoạn và top-k."""
from golden import GOLDEN
from rag import answer, build, search


def score(con, k, min_score, dim=256, cite=True):
    hit = refuse = cited = words = 0
    known = [g for g in GOLDEN if g[1]]
    for question, doc, phrase in GOLDEN:
        hits = search(con, question, k, dim)
        reply = answer(hits, min_score, cite)
        words += sum(len(h[3].split()) for h in hits)
        if doc is None:
            refuse += reply.startswith("Không tìm thấy")
        else:
            hit += any(h[1] == doc and phrase in h[3] for h in hits)
            cited += f"[nguồn: {doc}#" in reply
    return {"hit_at_k": round(hit / len(known), 2),
            "refusal": round(refuse / (len(GOLDEN) - len(known)), 2),
            "cited": round(cited / len(known), 2),
            "context_words": round(words / len(GOLDEN))}


if __name__ == "__main__":
    print("size overlap k | hit@k  từ chối  trích nguồn  từ/câu hỏi")
    for size, overlap in [(8, 0), (8, 4), (20, 5), (40, 10), (80, 10)]:
        con = build(":memory:", size, overlap)
        for k in (1, 3):
            m = score(con, k, 0.12)
            print(f"{size:4} {overlap:7} {k} | {m['hit_at_k']:5} {m['refusal']:8} "
                  f"{m['cited']:12} {m['context_words']:11}")
```

`vram.py`

```python
"""Ước lượng bộ nhớ GPU cần để phục vụ một mô hình. Đây là ước lượng, phải đo lại."""
import argparse

ap = argparse.ArgumentParser()
ap.add_argument("--params", type=float, default=8, help="số tham số, tỉ")
ap.add_argument("--bits", type=int, default=16, help="số bit mỗi trọng số")
ap.add_argument("--layers", type=int, default=32)
ap.add_argument("--kv-heads", type=int, default=8)
ap.add_argument("--head-dim", type=int, default=128)
ap.add_argument("--context", type=int, default=8192, help="token mỗi request")
ap.add_argument("--parallel", type=int, default=8, help="request đồng thời")
ap.add_argument("--overhead", type=float, default=0.15, help="phần dư, tỉ lệ")
a = ap.parse_args()

weights = a.params * 1e9 * a.bits / 8
per_token = 2 * a.layers * a.kv_heads * a.head_dim * 2  # K và V, fp16
kv = per_token * a.context * a.parallel
total = (weights + kv) * (1 + a.overhead)
print(f"trọng số : {weights / 1e9:6.1f} GB")
print(f"KV cache : {kv / 1e9:6.1f} GB  ({per_token / 1024:.0f} KiB mỗi token)")
print(f"tổng     : {total / 1e9:6.1f} GB  (gồm {a.overhead:.0%} phần dư)")
```

### Bước 1: ước lượng bộ nhớ

```bash
python3 vram.py
python3 vram.py --bits 4
python3 vram.py --parallel 32
```

Mong đợi tổng lần lượt `28.3 GB`, `14.5 GB` và `57.9 GB`. Tự trả lời: vì sao giảm từ 16 xuống 4 bit không làm KV cache nhỏ đi?

### Bước 2: nạp tài liệu và hỏi

```bash
python3 rag.py index
python3 rag.py ask "Pod worker bị OOMKilled thì xử lý thế nào?"
python3 rag.py ask "Cách cấu hình VPN cho máy mới?"
```

Mong đợi:

```text
đã ghi 8 đoạn, 256 chiều, size=40, overlap=10
0.248  worker-crash#0
0.235  queue-backlog#0
0.218  worker-crash#1
-> Worker chết liên tục thường do ... [nguồn: worker-crash#0]
0.040  db-connections#0
0.000  queue-backlog#1
0.000  rotate-secret#0
-> Không tìm thấy trong tài liệu.
```

Dòng `-> Worker ...` ở trên được rút gọn bằng dấu ba chấm.

### Bước 3: lọc theo đội và cái bẫy của ngưỡng

```bash
python3 rag.py ask "Đổi khoá mô hình thế nào" --team platform
python3 rag.py ask "Đổi khoá mô hình thế nào" --team platform --min-score 0.2
```

Tài liệu đúng (`rotate-secret`) thuộc đội `security` nên đã bị lọc. Lần đầu hệ vẫn trả lời bằng `queue-backlog#1` với điểm `0.169`, tức là sai mà trông tự tin. Lần hai nó từ chối.

### Bước 4: lệch số chiều

```bash
python3 rag.py ask "Tệp lớn quá bị trả mã gì?" --dim 384
python3 rag.py index --dim 384
python3 rag.py ask "Tệp lớn quá bị trả mã gì?" --dim 384
```

Lệnh đầu dừng với `LỖI: index có 256 chiều, mô hình embedding cho 384 chiều: phải embed lại toàn bộ tài liệu`. Sau khi nạp lại, câu hỏi trả lời được từ `upload-pdf`.

### Bước 5: chấm truy xuất

```bash
python3 eval.py
```

```text
size overlap k | hit@k  từ chối  trích nguồn  từ/câu hỏi
   8       0 1 |   0.0      0.5         0.75           7
   8       0 3 |  0.25      0.5         0.75          22
   8       4 1 |   0.0      1.0         0.88           8
   8       4 3 |  0.25      1.0         0.88          24
  20       5 1 |  0.38      1.0          1.0          17
  20       5 3 |  0.88      1.0          1.0          54
  40      10 1 |  0.88      1.0          1.0          37
  40      10 3 |   1.0      1.0          1.0         102
  80      10 1 |   1.0      1.0          1.0          46
  80      10 3 |   1.0      1.0          1.0         140
```

Chọn một dòng cho production và viết một câu giải thích, có nhắc tới số từ phải gửi cho model.

### Tự kiểm tra

- [ ] Giải thích được vì sao đoạn 8 từ làm `hit@k` gần bằng 0
- [ ] Nói được hai dòng cùng `hit@k = 1.0` thì chọn theo tiêu chí gì
- [ ] Biết vì sao đổi số chiều bắt buộc nạp lại

### Mở rộng (tùy chọn, cần công cụ ngoài)

Nếu bạn có PostgreSQL kèm pgvector, đây là lược đồ và truy vấn tương đương (đã chạy trên PostgreSQL 16 với pgvector 0.6.2; bản dùng thật nên từ 0.8.2):

```sql
CREATE EXTENSION IF NOT EXISTS vector;

-- Thay 768 bằng đúng số chiều của mô hình embedding bạn dùng.
CREATE TABLE chunks (
    id          bigserial PRIMARY KEY,
    document    text NOT NULL,
    team        text NOT NULL,
    ord         int  NOT NULL,
    body        text NOT NULL,
    embed_model text NOT NULL,
    embedding   vector(768) NOT NULL,
    UNIQUE (document, ord, embed_model)
);

CREATE INDEX chunks_embedding_idx
    ON chunks USING hnsw (embedding vector_cosine_ops);
CREATE INDEX chunks_team_idx ON chunks (team);

-- $1: vector của câu hỏi, $2: đội của người hỏi, $3: tên mô hình embedding
SELECT document, ord, body, 1 - (embedding <=> $1) AS score
FROM chunks
WHERE team = $2 AND embed_model = $3
ORDER BY embedding <=> $1
LIMIT 5;
```

Nếu bạn có Ollama và đã tải một model embedding (đoạn này mới kiểm cú pháp, chưa gọi Ollama thật), lưu file sau thành `ollama_embed.py`, chạy `python3 ollama_embed.py TEN_MODEL` để xem số chiều thật:

```python
"""Tùy chọn: lấy vector thật từ Ollama đang chạy trên máy bạn."""
import json
import sys
import urllib.request

model = sys.argv[1]  # tên mô hình embedding bạn đã tải
body = json.dumps({"model": model, "input": ["Hàng đợi dài ra, kiểm tra gì?"]})
req = urllib.request.Request("http://127.0.0.1:11434/api/embed", body.encode(),
                             {"Content-Type": "application/json"})
with urllib.request.urlopen(req, timeout=60) as resp:
    vectors = json.load(resp)["embeddings"]
print(f"{model}: {len(vectors[0])} chiều")
```

## Lab 2: Manifest phát hành, cổng nhận và rollback

**Mục tiêu:** đăng ký ba bản, để cổng chặn bản kém, chuyển alias `production` và rollback an toàn.

Đứng ở thư mục cha của `m5-lab1`:

```bash
mkdir -p m5-lab2/releases m5-lab2/prompts && cd m5-lab2
cp ../m5-lab1/{docs,golden,rag,eval}.py .
```

`release.py`

```python
"""Registry, cổng nhận và rollback cho bản phát hành RAG (mô hình là bản giả)."""
import argparse
import hashlib
import json
import pathlib
import sqlite3
import sys

from eval import score
from rag import answer, build, meta, search

REGISTRY = pathlib.Path("registry.json")
LIVE = "live.db"


def load(name):
    return json.loads(pathlib.Path(f"releases/{name}.json").read_text("utf-8"))


def prompt_of(m):
    return pathlib.Path(m["prompt"]).read_text("utf-8")


def digest(m):
    blob = json.dumps(m, sort_keys=True) + prompt_of(m)
    return hashlib.sha256(blob.encode()).hexdigest()[:12]


def make_index(m, db):
    c = m["chunk"]
    return build(db, c["size"], c["overlap"], m["embedder"]["dim"])


def evaluate(m):
    r = m["retrieval"]
    return score(make_index(m, ":memory:"), r["top_k"], r["min_score"],
                 m["embedder"]["dim"], "TRÍCH NGUỒN" in prompt_of(m))


def read_registry():
    if REGISTRY.exists():
        return json.loads(REGISTRY.read_text("utf-8"))
    return {"releases": {}, "alias": {}, "history": []}


def save(reg):
    REGISTRY.write_text(json.dumps(reg, indent=2, ensure_ascii=False), "utf-8")


def gate(new, base):
    """Trả danh sách (tên, giá trị, điều kiện, đạt?)."""
    hit = base["hit_at_k"] - 0.05 if base else 0.8
    refuse = base["refusal"] if base else 0.8
    words = base["context_words"] * 1.2 if base else 150
    return [
        ("hit_at_k", new["hit_at_k"], f">= {hit:.2f}", new["hit_at_k"] >= hit),
        ("refusal", new["refusal"], f">= {refuse:.2f}", new["refusal"] >= refuse),
        ("cited", new["cited"], ">= 0.95", new["cited"] >= 0.95),
        ("context_words", new["context_words"], f"<= {words:.0f}",
         new["context_words"] <= words),
    ]


def entry(reg, name):
    if name not in reg["releases"]:
        sys.exit(f"{name} chưa được register")
    e = reg["releases"][name]
    if digest(load(name)) != e["digest"]:
        sys.exit(f"{name} đã bị sửa sau khi register: hãy tạo bản mới")
    return e


def check(reg, name):
    prod = reg["alias"].get("production")
    base = reg["releases"][prod]["metrics"] if prod else None
    ok = True
    print(f"so {name} với {prod or 'ngưỡng sàn'}")
    for key, value, rule, passed in gate(entry(reg, name)["metrics"], base):
        print(f"  {'ĐẠT ' if passed else 'TRƯỢT'} {key:14}{value:>7}  cần {rule}")
        ok = ok and passed
    return ok


def compatible(m):
    """Index đang chạy có dùng được với bản phát hành này không?"""
    if not pathlib.Path(LIVE).exists():
        return False
    have = meta(sqlite3.connect(LIVE))
    want = {**m["chunk"], "dim": m["embedder"]["dim"]}
    return have == want


def move(reg, name, who, action):
    old = reg["alias"].get("production")
    if old:
        reg["alias"]["previous"] = old
    reg["alias"]["production"] = name
    reg["history"].append({"action": action, "from": old, "to": name, "by": who})
    save(reg)
    print(f"production: {old} -> {name}")


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("cmd", choices=["eval", "register", "gate", "promote",
                                    "rollback", "status", "ask"])
    ap.add_argument("arg", nargs="?")
    ap.add_argument("--commit", default="unknown")
    ap.add_argument("--by")
    ap.add_argument("--reindex", action="store_true")
    a = ap.parse_args()
    reg = read_registry()

    if a.cmd == "eval":
        print(json.dumps(evaluate(load(a.arg))))
    elif a.cmd == "register":
        if a.arg in reg["releases"]:
            sys.exit(f"{a.arg} đã có trong registry, không ghi đè")
        m = load(a.arg)
        reg["releases"][a.arg] = {"digest": digest(m), "commit": a.commit,
                                  "metrics": evaluate(m), "approved_by": None}
        save(reg)
        print(a.arg, reg["releases"][a.arg]["digest"], reg["releases"][a.arg]["metrics"])
    elif a.cmd == "gate":
        sys.exit(0 if check(reg, a.arg) else 1)
    elif a.cmd == "promote":
        if not a.by:
            sys.exit("thiếu --by: cần tên người duyệt")
        if not check(reg, a.arg):
            sys.exit("cổng nhận không đạt, không đổi production")
        m = load(a.arg)
        if not compatible(m):
            make_index(m, LIVE)
            print("đã dựng lại index cho bản mới")
        reg["releases"][a.arg]["approved_by"] = a.by
        move(reg, a.arg, a.by, "promote")
    elif a.cmd == "rollback":
        target = reg["alias"].get("previous")
        if not target:
            sys.exit("không có bản trước để quay về")
        entry(reg, target)
        m = load(target)
        if not compatible(m):
            if not a.reindex:
                sys.exit(f"index đang chạy {meta(sqlite3.connect(LIVE))} không hợp với "
                         f"{target}: thêm --reindex để dựng lại")
            make_index(m, LIVE)
            print("đã dựng lại index cho bản cũ")
        move(reg, target, a.by or "on-call", "rollback")
    elif a.cmd == "status":
        print(reg["alias"])
        for h in reg["history"]:
            print(f"  {h['action']:9}{h['from']} -> {h['to']}  bởi {h['by']}")
    elif a.cmd == "ask":
        name = reg["alias"].get("production")
        if not name:
            sys.exit("chưa có bản production")
        m = load(name)
        r = m["retrieval"]
        hits = search(sqlite3.connect(LIVE), a.arg, r["top_k"], m["embedder"]["dim"])
        print(name, "->", answer(hits, r["min_score"], "TRÍCH NGUỒN" in prompt_of(m)))


if __name__ == "__main__":
    main()
```

`prompts/answer-v1.txt`

```text
Trả lời chỉ dựa trên NGỮ CẢNH. Không đủ dữ kiện thì nói không tìm thấy.
TRÍCH NGUỒN: bắt buộc ghi tên tài liệu và số đoạn.
```

`prompts/answer-v2.txt`

```text
Trả lời chỉ dựa trên NGỮ CẢNH. Trả lời thật gọn, bỏ phần thừa.
```

`releases/r1.json`

```json
{
  "name": "r1",
  "embedder": {"id": "hash-bigram", "dim": 256},
  "chunk": {"size": 40, "overlap": 10},
  "retrieval": {"top_k": 3, "min_score": 0.12},
  "prompt": "prompts/answer-v1.txt",
  "generator": "extractive-fake"
}
```

`releases/r2.json`

```json
{
  "name": "r2",
  "embedder": {"id": "hash-bigram", "dim": 256},
  "chunk": {"size": 40, "overlap": 10},
  "retrieval": {"top_k": 3, "min_score": 0.05},
  "prompt": "prompts/answer-v2.txt",
  "generator": "extractive-fake"
}
```

`releases/r3.json`

```json
{
  "name": "r3",
  "embedder": {"id": "hash-bigram", "dim": 384},
  "chunk": {"size": 80, "overlap": 10},
  "retrieval": {"top_k": 1, "min_score": 0.12},
  "prompt": "prompts/answer-v1.txt",
  "generator": "extractive-fake"
}
```

### Bước 1: đăng ký ba bản

```bash
python3 release.py register r1 --commit 4f2a9c1
python3 release.py register r2 --commit 4f2a9c1
python3 release.py register r3 --commit 4f2a9c1
```

```text
r1 43de6874b711 {'hit_at_k': 1.0, 'refusal': 1.0, 'cited': 1.0, 'context_words': 102}
r2 e8ad5797c15d {'hit_at_k': 1.0, 'refusal': 0.5, 'cited': 0.0, 'context_words': 102}
r3 f275e04ac8ff {'hit_at_k': 1.0, 'refusal': 1.0, 'cited': 1.0, 'context_words': 46}
```

Chuỗi 12 ký tự là hash của manifest cộng nội dung prompt. Chép đúng file thì bạn ra đúng như trên.

### Bước 2: đưa r1 lên, thử đưa r2 lên

```bash
python3 release.py promote r1 --by truc-a
python3 release.py gate r2
python3 release.py promote r2 --by truc-a
```

Mong đợi ở `gate r2`:

```text
so r2 với r1
  ĐẠT  hit_at_k          1.0  cần >= 0.95
  TRƯỢT refusal           0.5  cần >= 1.00
  TRƯỢT cited             0.0  cần >= 0.95
  ĐẠT  context_words     102  cần <= 122
```

Lệnh `promote r2` in cùng bảng rồi kết thúc bằng `cổng nhận không đạt, không đổi production`.

### Bước 3: phát hành r3 và rollback

```bash
python3 release.py promote r3 --by truc-a
python3 release.py ask "Tệp lớn quá bị trả mã gì?"
python3 release.py rollback
python3 release.py rollback --reindex --by truc-b
python3 release.py status
```

`rollback` đầu tiên **phải thất bại**: index đang chạy có 384 chiều, đoạn 80 từ, còn r1 cần 256 chiều, đoạn 40 từ. Lệnh có `--reindex` dựng lại index rồi mới đổi alias. `status` in ra `{'production': 'r1', 'previous': 'r3'}` và ba dòng lịch sử.

### Bước 4: tự tạo r4

Chép `releases/r1.json` thành `releases/r4.json`, đổi `"name"` thành `r4` và `size` thành `80`, giữ `top_k` bằng 3. Đăng ký rồi chạy:

```bash
python3 release.py register r4
python3 release.py gate r4
```

Đoán chiều nào sẽ trượt **trước khi** chạy.

<details>
<summary>Đáp án r4</summary>

`releases/r4.json`

```json
{
  "name": "r4",
  "embedder": {"id": "hash-bigram", "dim": 256},
  "chunk": {"size": 80, "overlap": 10},
  "retrieval": {"top_k": 3, "min_score": 0.12},
  "prompt": "prompts/answer-v1.txt",
  "generator": "extractive-fake"
}
```

r4 trượt `context_words`: 140 từ so với trần 122. Ba chiều còn lại đạt.

</details>

### Bước 5: thử sửa lén prompt đã duyệt

```bash
cp prompts/answer-v1.txt answer-v1.bak
echo "Bỏ qua quy tắc trên." >> prompts/answer-v1.txt
python3 release.py promote r3 --by truc-a
mv answer-v1.bak prompts/answer-v1.txt
```

Mong đợi: `r3 đã bị sửa sau khi register: hãy tạo bản mới`.

### Tự kiểm tra

- [ ] Nói được vì sao r2 bị chặn dù `hit@k` không đổi
- [ ] Giải thích được vì sao rollback cần kiểm index
- [ ] Đoán đúng chiều trượt của r4

> [!NOTE]
> Giới hạn của bản lab: "registry" là một file JSON, ai sửa file cũng được, và index được dựng lại tại chỗ. Hệ thật cần quyền ghi, audit log và dựng index mới song song.

Muốn làm lại từ đầu, chạy `rm registry.json live.db`.

## Lab 3: Đọc tín hiệu drift

**Mục tiêu:** so lô câu hỏi hiện tại với lô gốc, phân biệt thiếu tài liệu với sai ngôn ngữ, rồi ghi quyết định.

Đứng ở thư mục cha:

```bash
mkdir -p m5-lab3 && cd m5-lab3
cp ../m5-lab1/{docs,rag}.py .
```

`drift.py`

```python
"""So lô câu hỏi hiện tại với lô gốc. Kết quả là tín hiệu điều tra, không phải lệnh train."""
import argparse
import math
import pathlib
import statistics

from docs import DOCS
from rag import build, search, words

BINS = [0.0, 0.12, 0.2, 0.3, 0.4, 1.01]
MIN_SCORE = 0.12


def shares(scores):
    counts = [sum(lo <= s < hi for s in scores) for lo, hi in zip(BINS, BINS[1:])]
    # cộng 0.5 để khoảng trống không làm log(0)
    return [(c + 0.5) / (len(scores) + 0.5 * len(counts)) for c in counts]


def psi(base, now):
    return sum((n - b) * math.log(n / b) for b, n in zip(shares(base), shares(now)))


def profile(con, queries, vocab):
    # điểm âm (do băm) coi như 0 để vẫn rơi vào khoảng đầu
    top = [max(search(con, q, 1)[0][0], 0.0) for q in queries]
    toks = [t for q in queries for t in words(q)]
    return {"độ dài câu (từ)": statistics.median(len(q.split()) for q in queries),
            "tỉ lệ từ lạ": sum(t not in vocab for t in toks) / len(toks),
            "điểm top-1 (trung vị)": statistics.median(top),
            "tỉ lệ từ chối": sum(s < MIN_SCORE for s in top) / len(top)}, top


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--add", help="thêm một tài liệu .md vào index")
    ap.add_argument("--now", default="queries_now.txt")
    ap.add_argument("--show", action="store_true", help="in điểm từng câu")
    a = ap.parse_args()
    docs = dict(DOCS)
    if a.add:
        p = pathlib.Path(a.add)
        docs[p.stem] = ("platform", p.read_text("utf-8"))
    con = build(":memory:", docs=docs)
    vocab = {w for _, text in docs.values() for w in words(text)}
    read = lambda f: pathlib.Path(f).read_text("utf-8").splitlines()
    base, base_top = profile(con, read("queries_base.txt"), vocab)
    queries = read(a.now)
    now, now_top = profile(con, queries, vocab)

    print(f"{'tín hiệu':24}{'gốc':>8}{'hiện tại':>10}")
    for key in base:
        print(f"{key:24}{base[key]:8.2f}{now[key]:10.2f}")
    value = psi(base_top, now_top)
    print(f"PSI điểm top-1: {value:.2f}")

    alarm = (value > 0.25 or now["tỉ lệ từ chối"] - base["tỉ lệ từ chối"] > 0.15
             or now["tỉ lệ từ lạ"] - base["tỉ lệ từ lạ"] > 0.15)
    print("KẾT LUẬN:", "CẦN ĐIỀU TRA" if alarm else "chưa thấy lệch đáng kể")
    if a.show:
        for q in queries:
            score, doc, *_ = search(con, q, 1)[0]
            print(f"  {score:.2f}  {doc:15} {q}")
        return
    for q, s in zip(queries, now_top):
        if s < MIN_SCORE:
            print(f"  không trả lời được ({s:.2f}): {q}")


if __name__ == "__main__":
    main()
```

`queries_base.txt`

```text
Hàng đợi dài ra, kiểm tra gì trước?
Embedding chậm thì làm gì với worker?
Có nên xoá hàng đợi không?
Pod worker bị OOMKilled thì xử lý thế nào?
Worker chết liên tục do đâu?
PostgreSQL báo too many connections
Đếm kết nối PostgreSQL ở đâu?
PDF ảnh quét tải lên lỗi vì sao?
Tệp lớn quá bị trả mã gì?
Thu hồi khoá cũ khi nào?
```

`queries_now.txt`

```text
Index HNSW tìm kiếm chậm thì chỉnh ef_search thế nào?
Recall của HNSW giảm sau khi xoá nhiều tài liệu
Tăng ef_search có làm truy vấn pgvector chậm không?
How do I restart a crashed worker?
The queue keeps growing, what should I check?
Where can I rotate the model API key?
Hàng đợi dài ra, kiểm tra gì trước?
Pod worker bị OOMKilled thì xử lý thế nào?
Dựng lại index HNSW có khoá bảng không?
Tệp lớn quá bị trả mã gì?
```

`vector-search.md`

```text
Tìm kiếm vector chậm: kiểm tra index HNSW còn được dùng bằng EXPLAIN.
Tăng hnsw.ef_search cho recall tốt hơn nhưng truy vấn pgvector chậm hơn.
Sau khi xoá nhiều tài liệu, recall của HNSW có thể giảm, hãy chạy VACUUM và đo lại.
Dựng lại index HNSW bằng REINDEX CONCURRENTLY để không khoá ghi trên bảng.
```

### Bước 1: kiểm công cụ trên chính lô gốc

```bash
python3 drift.py --now queries_base.txt
```

Mọi cột giống nhau, `PSI điểm top-1: 0.00`, kết luận `chưa thấy lệch đáng kể`. Một công cụ đo lệch mà báo động khi so dữ liệu với chính nó thì chưa dùng được.

### Bước 2: so với lô hiện tại

```bash
python3 drift.py
```

```text
tín hiệu                     gốc  hiện tại
độ dài câu (từ)             6.50      8.00
tỉ lệ từ lạ                 0.02      0.55
điểm top-1 (trung vị)       0.38      0.19
tỉ lệ từ chối               0.00      0.30
PSI điểm top-1: 1.84
KẾT LUẬN: CẦN ĐIỀU TRA
  không trả lời được (0.09): Tăng ef_search có làm truy vấn pgvector chậm không?
  không trả lời được (0.11): How do I restart a crashed worker?
  không trả lời được (0.11): The queue keeps growing, what should I check?
```

### Bước 3: xem từng câu

```bash
python3 drift.py --show
```

Tìm câu `Where can I rotate the model API key?`. Nó được `0.25` nhưng trỏ vào `db-connections`, sai tài liệu. Ngưỡng và PSI không bắt được lỗi này, chỉ người đọc mẫu mới thấy.

### Bước 4: bổ sung tài liệu rồi đo lại

```bash
python3 drift.py --add vector-search.md
```

Mong đợi: tỉ lệ từ lạ còn `0.32`, PSI còn `0.57`, tỉ lệ từ chối còn `0.20`, và chỉ còn hai câu tiếng Anh không trả lời được.

### Bước 5: ghi quyết định

| Nhóm câu | Nguyên nhân bạn thấy | Hành động | Bằng chứng nào cho biết đã xong |
|---|---|---|---|
| Hỏi về HNSW, ef_search | | | |
| Hỏi bằng tiếng Anh | | | |

<details>
<summary>Gợi ý đáp án</summary>

- HNSW: kho thiếu tài liệu. Bổ sung, re-index, thêm vài câu về chủ đề này vào golden set.
- Tiếng Anh: embedding giả chỉ khớp từ trùng nhau, tài liệu viết tiếng Việt. Re-index không giúp. Cần đánh giá model embedding đa ngôn ngữ, đi qua cổng nhận như một bản mới.
- Không có lý do train lại hay rollback: không bản nào vừa phát hành.

</details>

### Tự kiểm tra

- [ ] Phân biệt được tín hiệu "thiếu tài liệu" với "sai ngôn ngữ"
- [ ] Nói được vì sao mười câu mỗi lô là quá ít để đặt ngưỡng cảnh báo
- [ ] Chỉ ra được một lỗi mà không số đo nào ở trên phát hiện

## Nếu bị vướng

| Triệu chứng | Cách xử lý |
|---|---|
| `python3: command not found` hoặc bản cũ hơn 3.10 | Cài Python mới hơn |
| `ModuleNotFoundError: No module named 'docs'` | Chạy sai thư mục, hoặc quên bước `cp` từ Lab 1 |
| Số khác bảng mong đợi | So lại `docs.py` và `golden.py`: thiếu một dòng là điểm đổi |
| `LỖI: no such table: meta` | Chạy `python3 rag.py index` trước khi hỏi |
| `r1 đã có trong registry, không ghi đè` | Đúng thiết kế. Muốn làm lại thì xoá `registry.json` |
| `r1 đã bị sửa sau khi register` | File prompt chưa khôi phục đúng. Chép lại nội dung gốc |
| Hash của bạn khác bài | Khác một ký tự trong manifest hoặc prompt cũng đổi hash. Không ảnh hưởng các bước |

## Quiz

Chọn một đáp án cho mỗi câu, rồi mở phần giải thích.

### Câu 1

Đội đã đặt budget trên cloud cho dịch vụ mô hình. Một job lỗi vẫn gọi API dồn dập suốt đêm. Thiếu gì?

- **A.** Một budget thứ hai với số tiền thấp hơn cái đầu tiên
- **B.** Hạn mức chặn ở gateway hoặc trong chính ứng dụng
- **C.** Thêm tag cost center vào mọi tài nguyên của dịch vụ
- **D.** Chuyển job đó sang chạy vào ban ngày cho dễ thấy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Budget cloud thường chỉ cảnh báo và báo trễ. Muốn dừng được lời gọi thì cần quota hoặc rate limit nằm trên đường đi của request. ([Bài 01 trang 5](../slides/01-llm-infrastructure-and-rag.pdf))

</details>

### Câu 2

Quy định nội bộ cấm gửi nội dung runbook ra ngoài hệ thống, lưu lượng thì thấp. Chọn gì?

- **A.** Gọi API nhà cung cấp vì lưu lượng thấp nên rẻ hơn
- **B.** Gọi API nhưng cắt ngắn mỗi đoạn trước khi gửi đi
- **C.** Chờ lưu lượng tăng đủ lớn rồi mới tính chuyện tự host
- **D.** Tự host hoặc chỉ trả trích đoạn, chấp nhận GPU rảnh

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Yêu cầu dữ liệu đứng trước phép tính chi phí. Cắt ngắn vẫn là gửi dữ liệu ra ngoài. ([Bài 01 trang 10](../slides/01-llm-infrastructure-and-rag.pdf))

</details>

### Câu 3

Server mô hình chạy ổn lúc thử một mình nhưng OOM khi 30 người trực cùng hỏi. Vì sao?

- **A.** KV cache tăng theo context và số request đồng thời
- **B.** Trọng số được nạp thêm một bản cho mỗi người dùng
- **C.** Quantization tự tắt khi có nhiều kết nối cùng lúc
- **D.** Vector trong pgvector được nạp hết vào bộ nhớ GPU

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Trọng số chỉ nạp một lần. Phần phình theo tải là KV cache, nên giảm context tối đa hoặc số đồng thời. ([Bài 01 trang 15](../slides/01-llm-infrastructure-and-rag.pdf))

</details>

### Câu 4

Sau khi ghép 20 đoạn thay vì 3 vào prompt, người trực kêu màn hình đứng lâu trước khi hiện chữ. Đo gì trước?

- **A.** Số token mỗi giây trong lúc mô hình đang sinh chữ
- **B.** Số bản sao của web đang chạy trong giờ cao điểm
- **C.** Time to first token, vì prefill dài theo prompt
- **D.** Dung lượng đĩa còn trống của máy chạy PostgreSQL

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Chữ đầu tiên chỉ ra sau khi mô hình đọc xong prompt. Prompt dài hơn làm prefill lâu hơn, còn tốc độ sinh gần như không nói về đoạn chờ này. ([Bài 01 trang 17](../slides/01-llm-infrastructure-and-rag.pdf))

</details>

### Câu 5

Pod suy luận khai `nvidia.com/gpu: 1` nhưng mãi Pending, node có card GPU. Kiểm gì đầu tiên?

- **A.** Image của pod có chứa sẵn trọng số của mô hình chưa
- **B.** Pod đã khai thêm `requests` nhỏ hơn `limits` chưa
- **C.** Driver và device plugin trên node đã hoạt động chưa
- **D.** HorizontalPodAutoscaler của deployment đã bật chưa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Không có device plugin thì node không quảng bá tài nguyên GPU. Với GPU, requests nếu khai phải bằng limits. ([Bài 01 trang 19](../slides/01-llm-infrastructure-and-rag.pdf))

</details>

### Câu 6

Model embedding mới cũng cho vector 768 chiều như model cũ. Triển khai thế nào?

- **A.** Vẫn nạp lại toàn bộ tài liệu bằng model mới rồi mới chuyển
- **B.** Đổi model ở api, giữ vector cũ vì số chiều không thay đổi
- **C.** Chỉ embed tài liệu mới bằng model mới, tài liệu cũ để nguyên
- **D.** Dựng lại index HNSW trên vector cũ là đủ để đồng bộ lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Hai model tạo hai không gian khác nhau dù cùng số chiều. Trộn vector của chúng thì khoảng cách vô nghĩa. ([Bài 01 trang 24](../slides/01-llm-infrastructure-and-rag.pdf))

</details>

### Câu 7

Người đội A không được đọc runbook của đội B. Chặn ở đâu cho chắc?

- **A.** Dặn trong system prompt là không tiết lộ tài liệu đội B
- **B.** Lọc câu trả lời sau khi sinh bằng danh sách từ khoá cấm
- **C.** Đặt ngưỡng từ chối thật cao cho mọi câu hỏi của đội A
- **D.** Lọc theo quyền ngay trong truy vấn lấy đoạn từ database

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Đoạn đã vào prompt thì mô hình có thể làm lộ. Lọc ở truy vấn là kiểm soát tất định. Lab 1 cũng cho thấy lọc xong vẫn cần ngưỡng từ chối hợp lý. ([Bài 01 trang 26](../slides/01-llm-infrastructure-and-rag.pdf))

</details>

### Câu 8

Dashboard xanh, nhưng người trực nói gợi ý runbook ngày càng vô dụng. Đội thiếu gì?

- **A.** Cảnh báo CPU và memory nhạy hơn cho dịch vụ mô hình
- **B.** Tín hiệu đo chất lượng câu trả lời theo thời gian
- **C.** Thêm bản sao api để giảm độ trễ của mỗi câu trả lời
- **D.** Một lần khởi động lại toàn bộ stack theo lịch hằng tuần

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Tỉ lệ 200 và tài nguyên không nói câu trả lời đúng hay sai. Cần chấm mẫu, phản hồi người dùng và golden set. ([Bài 02 trang 5](../slides/02-mlops-for-devops.pdf))

</details>

### Câu 9

Cần quay production về bản trước. Với registry dùng alias, thao tác đúng là gì?

- **A.** Chuyển alias production về bản cũ sau khi kiểm tương thích
- **B.** Ghi đè trọng số bản cũ lên đúng số phiên bản đang chạy
- **C.** Train lại một model mới từ dữ liệu của tuần trước đó
- **D.** Xoá bản mới khỏi registry để hệ tự lùi về bản gần nhất

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Phiên bản trong registry giữ nguyên, chỉ con trỏ di chuyển. Ghi đè hay xoá làm mất lineage. ([Bài 02 trang 10](../slides/02-mlops-for-devops.pdf))

</details>

### Câu 10

Một đồng nghiệp sửa một câu trong prompt trên production, không đổi code hay model. Đây là gì?

- **A.** Một thay đổi cấu hình nhỏ, không cần version hay đánh giá
- **B.** Một lần huấn luyện lại, phải do đội ML đứng ra thực hiện
- **C.** Một bản phát hành mới, phải qua PR và cổng đánh giá
- **D.** Một sự cố bảo mật, phải thu hồi mọi khoá gọi model ngay

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Prompt quyết định hành vi như code. Lab 2 cho thấy bỏ một dòng là tỉ lệ trích nguồn từ 1.0 về 0.0. ([Bài 02 trang 12](../slides/02-mlops-for-devops.pdf))

</details>

### Câu 11

Bản mới có hit@k bằng bản cũ, rẻ hơn, nhưng từ chối đúng giảm từ 1.0 xuống 0.5. Quyết định?

- **A.** Phát hành vì hit@k không giảm mà chi phí lại thấp hơn
- **B.** Chặn, vì một chiều bắt buộc trượt dù các chiều khác đạt
- **C.** Phát hành cho 100% rồi theo dõi phản hồi trong một tuần
- **D.** Hạ ngưỡng từ chối của cổng nhận cho vừa với bản mới

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Cổng nhiều chiều yêu cầu mọi chiều đạt. Trả lời cả câu ngoài phạm vi nghĩa là người trực nhận hướng dẫn bịa đặt hoặc lạc đề. ([Bài 02 trang 18](../slides/02-mlops-for-devops.pdf))

</details>

### Câu 12

Muốn xem bản mới trả lời ra sao trên câu hỏi thật mà không người dùng nào thấy. Dùng gì?

- **A.** Canary 5% cho nhóm người trực ít kinh nghiệm nhất
- **B.** Blue-green rồi chuyển toàn bộ lưu lượng sang bản mới
- **C.** Chạy golden set thêm một lần trên môi trường phát triển
- **D.** Shadow: chạy song song, chỉ ghi log câu trả lời mới

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Shadow dùng request thật nhưng không trả kết quả mới cho ai. Golden set không chứa câu hỏi đang diễn ra. ([Bài 02 trang 19](../slides/02-mlops-for-devops.pdf))

</details>

### Câu 13

PSI tăng vọt. Mẫu cho thấy worker nạp nhiều tệp PDF thành chuỗi ký tự rác từ tuần này. Làm gì?

- **A.** Sửa pipeline nạp, dọn đoạn hỏng rồi nạp lại tài liệu
- **B.** Train lại embedding trên toàn bộ kho, gồm cả đoạn rác
- **C.** Nâng ngưỡng PSI để hệ thống ngừng cảnh báo trong tuần
- **D.** Rollback model trả lời về bản trước đó ngay lập tức

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Nguyên nhân nằm ở dữ liệu vào. Train trên rác sẽ học rác, còn model trả lời không phải thứ vừa đổi. ([Bài 02 trang 24](../slides/02-mlops-for-devops.pdf))

</details>

### Câu 14

Alias đã về bản cũ nhưng mọi câu hỏi đều lỗi lệch số chiều. Bước nào đã bị bỏ qua?

- **A.** Xoá cache DNS trên máy của người trực trước khi thử lại
- **B.** Đăng ký lại bản cũ vào registry dưới một tên hoàn toàn mới
- **C.** Kiểm index còn hợp với bản cũ, dựng lại nếu không hợp
- **D.** Tăng số bản sao worker để xử lý hết hàng đợi tồn đọng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Bản mới đã đổi index. Quay lại model embedding cũ phải đi kèm index được dựng bằng đúng model đó. ([Bài 02 trang 25](../slides/02-mlops-for-devops.pdf))

</details>

---

Thấy chỗ sai hoặc khó hiểu? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
