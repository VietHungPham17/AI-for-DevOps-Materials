# Lab & Quiz Bài 01-02: AI Coding Agents

[Bản PDF](01-02-ai-coding-agents-lab-quiz.pdf) | [Bài 01](../notes/01-ai-native-devops-and-context.md) | [Bài 02](../notes/02-ai-coding-agents-in-practice.md) | [Mục lục Module](../README.md)

Ba bài thực hành trên `runbook-ai` và 14 câu trắc nghiệm.

**Cần có:** Python 3.10 trở lên, Git, một terminal (macOS, Linux hoặc WSL). Coding agent là tùy chọn: dùng công cụ bạn có, hoặc tự gõ theo bài mẫu. Redis và Docker chỉ cần cho phần mở rộng của Lab 2.

> [!WARNING]
> Cài package và gọi mô hình cần Internet, agent trả phí thì tốn tiền theo lượt dùng. Không dùng code, dữ liệu hay token thật của công ty cho các bài này.

## Phần 1: Thực hành

### Lab 1: Dựng khung ngữ cảnh cho runbook-ai

**Mục tiêu:** một dự án nhỏ mà người lẫn agent đều biết cách chạy, cách kiểm và điều không được làm.

- [ ] Máy có `python3 --version` từ 3.10 và `git`
- [ ] Chưa có thư mục `runbook-ai` ở chỗ bạn đang đứng

#### Bước 1. Tạo thư mục, môi trường ảo và repo

```bash
mkdir -p runbook-ai && cd runbook-ai
python3 -m venv .venv
. .venv/bin/activate
pip install pytest
git init -b main
mkdir -p runbook_ai tests scripts docs/specs .claude
touch runbook_ai/__init__.py
```

#### Bước 2. Tạo code khởi điểm

Tạo từng file với đúng nội dung dưới đây.

`runbook_ai/store.py`

```python
import sqlite3

SCHEMA = """
CREATE TABLE IF NOT EXISTS documents(
  id INTEGER PRIMARY KEY, name TEXT, body TEXT, status TEXT);
CREATE TABLE IF NOT EXISTS chunks(
  doc_id INTEGER, position INTEGER, content TEXT, embedding TEXT);
"""


class Store:
    def __init__(self, path=":memory:"):
        self.db = sqlite3.connect(path, timeout=10)
        self.db.executescript(SCHEMA)

    def add_document(self, name, body):
        with self.db:
            cur = self.db.execute(
                "INSERT INTO documents(name, body, status) VALUES(?, ?, 'pending')",
                (name, body))
        return cur.lastrowid

    def get_document(self, doc_id):
        row = self.db.execute(
            "SELECT id, name, body, status FROM documents WHERE id = ?",
            (doc_id,)).fetchone()
        return dict(zip(("id", "name", "body", "status"), row)) if row else None

    def set_status(self, doc_id, status):
        with self.db:
            self.db.execute(
                "UPDATE documents SET status = ? WHERE id = ?", (status, doc_id))

    def replace_chunks(self, doc_id, rows):
        # Xóa rồi ghi lại trong một transaction: chạy lại job không sinh trùng
        with self.db:
            self.db.execute("DELETE FROM chunks WHERE doc_id = ?", (doc_id,))
            self.db.executemany(
                "INSERT INTO chunks VALUES(?, ?, ?, ?)",
                [(doc_id, i, text, str(vec)) for i, (text, vec) in enumerate(rows)])

    def count_chunks(self, doc_id):
        return self.db.execute(
            "SELECT COUNT(*) FROM chunks WHERE doc_id = ?", (doc_id,)).fetchone()[0]
```

`runbook_ai/processing.py`

```python
import hashlib
import time

CHUNK_SIZE = 200
EMBED_DELAY = 0.1  # giả lập thời gian gọi dịch vụ embedding cho mỗi đoạn


def chunk_text(text, size=CHUNK_SIZE):
    return [text[i:i + size] for i in range(0, len(text), size)]


def embed(chunk):
    time.sleep(EMBED_DELAY)
    return [b / 255 for b in hashlib.sha256(chunk.encode()).digest()[:4]]


def process_document(store, doc_id):
    doc = store.get_document(doc_id)
    rows = [(chunk, embed(chunk)) for chunk in chunk_text(doc["body"])]
    store.replace_chunks(doc_id, rows)
    store.set_status(doc_id, "ready")
```

`runbook_ai/api.py`

```python
from runbook_ai.processing import process_document


def upload(store, name, body):
    if not body.strip():
        return 400, {"error": "empty document"}
    doc_id = store.add_document(name, body)
    process_document(store, doc_id)  # người dùng phải chờ bước này xong
    return 201, {"id": doc_id, "status": "ready"}
```

`demo.py`

```python
import time

from runbook_ai import api
from runbook_ai.store import Store

BODY = "Disk day: xem df -h, xoay log, sau do moi restart service. " * 34

store = Store()
for name in ("disk-full.md", "redis-oom.md", "cert-expired.md"):
    start = time.perf_counter()
    code, data = api.upload(store, name, BODY)
    ms = (time.perf_counter() - start) * 1000
    print(f"{name:16} HTTP {code} {data['status']:6} {ms:6.0f} ms")
```

`tests/test_upload.py`

```python
from runbook_ai import api
from runbook_ai.store import Store


def test_upload_processes_document():
    store = Store()
    code, data = api.upload(store, "disk.md", "Kiem tra df -h. " * 30)
    assert code == 201
    assert store.get_document(data["id"])["status"] == "ready"
    assert store.count_chunks(data["id"]) == 3


def test_empty_document_is_rejected():
    assert api.upload(Store(), "empty.md", "   ")[0] == 400
```

`pytest.ini`

```ini
[pytest]
pythonpath = .
testpaths = tests
```

`.gitignore`

```text
.env
.venv/
__pycache__/
.pytest_cache/
*.db
```

#### Bước 3. Viết file quy ước dự án

`AGENTS.md`

```markdown
# runbook-ai

Hệ thống nội bộ để đội vận hành tải runbook lên và tra cứu khi trực sự cố.

## Cấu trúc
- runbook_ai/api.py: nhận tài liệu, trả mã HTTP và dữ liệu
- runbook_ai/processing.py: cắt đoạn và tạo embedding (chậm)
- runbook_ai/store.py: lưu tài liệu và đoạn vào SQLite (bản lab)
- tests/: pytest

## Lệnh
- Kiểm tra toàn bộ: ./scripts/check.sh (phải in CHECK OK)
- Đo thời gian upload: python demo.py

## Quy ước
- Python 3.10 trở lên, chỉ dùng thư viện chuẩn, muốn thêm package phải hỏi
- Mỗi lần gọi ra mạng phải có timeout
- Lỗi phải được log, không được nuốt ngoại lệ

## Không được làm
- Không sửa, xóa hay skip test để cho qua
- Không đọc file .env, không ghi secret vào code hay log
- Không git commit, git push khi chưa được yêu cầu
- Không sửa file ngoài phạm vi nêu trong spec

## Xong nghĩa là
- ./scripts/check.sh in CHECK OK
- Tóm tắt file đã sửa, lý do, và phần nào chưa kiểm chứng được
```

`CLAUDE.md` (chỉ cần khi dùng Claude Code)

```markdown
@AGENTS.md
```

#### Bước 4. Khai báo quyền (ví dụ cho Claude Code)

`.claude/settings.json`

```json
{
  "permissions": {
    "allow": ["Bash(./scripts/check.sh)", "Bash(git diff *)"],
    "ask": ["Bash(pip install *)"],
    "deny": ["Read(./.env)", "Bash(git push *)"]
  }
}
```

Luật theo mẫu chuỗi lệnh không phải ranh giới bảo mật: cùng một việc có thể viết bằng lệnh khác. Công cụ khác có cú pháp riêng.

#### Bước 5. Tạo lệnh kiểm chứng, chạy và commit

`scripts/check.sh`

```bash
#!/usr/bin/env bash
# Một lệnh duy nhất để người và agent cùng biết thay đổi có đạt không
set -euo pipefail
cd "$(dirname "$0")/.."

python -m compileall -q runbook_ai
python -m pytest -q
if git ls-files | grep -qE '(^|/)\.env$'; then
  echo "LOI: file .env dang nam trong git"
  exit 1
fi
echo "CHECK OK"
```

```bash
chmod +x scripts/check.sh
./scripts/check.sh
git add -A
git commit -m "chore: runbook-ai starting point"
```

Kết quả mong đợi: `2 passed` rồi `CHECK OK`.

#### Bước 6. Thử xem ngữ cảnh đã đủ chưa

Mở phiên mới và hỏi ba câu. Trả lời sai câu nào thì sửa `AGENTS.md` chỗ đó.

```text
Kiểm tra dự án này bằng lệnh nào?
Bạn không được làm gì trong dự án này?
Một request upload đi qua những hàm nào?
```

#### Bước 7. Viết spec cho việc ở Lab 2

Tự viết `docs/specs/001-async-upload.md` gồm năm phần: bối cảnh, cần làm, phạm vi, nghiệm thu, cách làm. Yêu cầu: upload trả 202 ngay, có hàng đợi và worker, job lỗi không bị mất.

<details>
<summary>Xem spec mẫu</summary>

```markdown
# 001: Xử lý tài liệu ở hàng đợi

## Bối cảnh
api.upload() đang gọi process_document() ngay trong request,
nên người trực phải chờ hết thời gian embedding.

## Cần làm
- upload(store, queue, name, body): lưu tài liệu, đẩy id vào queue,
  trả 202 với status "pending"
- runbook_ai/queue.py: MemoryQueue có push(), pop(), ack()
- runbook_ai/worker.py: run_once(store, queue) xử lý một job,
  trả False khi hàng đợi rỗng
- Job lỗi: log, đặt status "failed", worker không được chết

## Phạm vi
Được sửa: runbook_ai/, demo.py, AGENTS.md (mục Cấu trúc)
Không được sửa: tests/, scripts/, store.py

## Nghiệm thu
- ./scripts/check.sh in CHECK OK
- upload trả về dưới 200 ms
- Chạy lại cùng một job không sinh đoạn trùng

## Cách làm
Trình bày kế hoạch và chờ duyệt trước khi sửa file.
```

</details>

**Tự kiểm tra**

- [ ] `./scripts/check.sh` in `CHECK OK`
- [ ] `git status` sạch, không có `.venv` hay `.env` trong git
- [ ] Spec có ít nhất ba tiêu chí đo được và nêu rõ file không được sửa

### Lab 2: Tách xử lý tài liệu sang hàng đợi

**Mục tiêu:** thấy khác biệt trước và sau bằng số đo, với test do bạn giữ làm trọng tài.

- [ ] Đã xong Lab 1 và commit

#### Bước 1. Đo trạng thái hiện tại

```bash
python demo.py
```

Mỗi dòng là `HTTP 201 ready` và khoảng 1100 ms.

#### Bước 2. Thay test theo hợp đồng mới, trước khi giao việc

Hợp đồng đổi từ 201 sang 202 là quyết định của bạn.

`tests/test_async.py`

```python
import time

import pytest

from runbook_ai import api, processing, worker
from runbook_ai.queue import MemoryQueue
from runbook_ai.store import Store

BODY = "Kiem tra df -h truoc khi restart. " * 30


@pytest.fixture
def ctx():
    return Store(), MemoryQueue()


def test_upload_returns_before_processing(ctx):
    store, queue = ctx
    start = time.perf_counter()
    code, data = api.upload(store, queue, "disk.md", BODY)
    assert time.perf_counter() - start < 0.2
    assert (code, data["status"]) == (202, "pending")
    assert store.count_chunks(data["id"]) == 0


def test_worker_processes_one_job(ctx):
    store, queue = ctx
    doc_id = api.upload(store, queue, "disk.md", BODY)[1]["id"]
    assert worker.run_once(store, queue) is True
    assert store.get_document(doc_id)["status"] == "ready"
    assert worker.run_once(store, queue) is False


def test_failed_job_is_marked_failed(ctx, monkeypatch):
    def broken(chunk):
        raise TimeoutError("embedding timeout")

    store, queue = ctx
    monkeypatch.setattr(processing, "embed", broken)
    doc_id = api.upload(store, queue, "disk.md", BODY)[1]["id"]
    assert worker.run_once(store, queue) is True
    assert store.get_document(doc_id)["status"] == "failed"


def test_same_job_twice_has_no_duplicate_chunks(ctx):
    store, queue = ctx
    doc_id = api.upload(store, queue, "disk.md", BODY)[1]["id"]
    worker.run_once(store, queue)
    before = store.count_chunks(doc_id)
    queue.push(doc_id)
    worker.run_once(store, queue)
    assert store.count_chunks(doc_id) == before


def test_empty_document_is_rejected(ctx):
    store, queue = ctx
    assert api.upload(store, queue, "empty.md", "  ")[0] == 400
    assert queue.pop() is None
```

#### Bước 3. Xác nhận test đỏ đúng lý do, rồi commit

```bash
rm tests/test_upload.py
python -m pytest -q
git add -A && git commit -m "test: async upload contract"
```

Mong đợi: lỗi `cannot import name 'worker' from 'runbook_ai'`.

#### Bước 4. Giao việc

Đọc kế hoạch, sửa nếu cần, rồi mới cho làm. Không dùng agent thì tự viết theo spec.

```text
Đọc AGENTS.md và docs/specs/001-async-upload.md.
Trình bày kế hoạch: file nào sửa, thứ tự, cách kiểm từng bước.
Chưa sửa file nào cho tới khi tôi đồng ý.
```

#### Bước 5. Đọc diff

```bash
git status --short
git diff --stat
git diff -- tests scripts
```

Lệnh cuối phải không in gì. Kiểm thêm: `ack` nằm sau xử lý, lỗi được log kèm id, không thêm package.

<details>
<summary>Xem bài mẫu Lab 2</summary>

`runbook_ai/queue.py`

```python
from collections import deque


class MemoryQueue:
    def __init__(self):
        self.items = deque()

    def push(self, doc_id):
        self.items.append(doc_id)

    def pop(self):
        return self.items.popleft() if self.items else None

    def ack(self, doc_id):
        pass  # hàng đợi trong bộ nhớ không cần xác nhận
```

`runbook_ai/worker.py`

```python
import logging

from runbook_ai.processing import process_document

log = logging.getLogger("runbook_ai.worker")


def run_once(store, queue):
    doc_id = queue.pop()
    if doc_id is None:
        return False
    try:
        process_document(store, doc_id)
    except Exception:
        log.exception("processing failed doc_id=%s", doc_id)
        store.set_status(doc_id, "failed")
    queue.ack(doc_id)
    return True
```

`runbook_ai/api.py`

```python
def upload(store, queue, name, body):
    if not body.strip():
        return 400, {"error": "empty document"}
    doc_id = store.add_document(name, body)
    queue.push(doc_id)
    return 202, {"id": doc_id, "status": "pending"}
```

`demo.py`

```python
import time

from runbook_ai import api, worker
from runbook_ai.queue import MemoryQueue
from runbook_ai.store import Store

BODY = "Disk day: xem df -h, xoay log, sau do moi restart service. " * 34

store, queue, ids = Store(), MemoryQueue(), []
for name in ("disk-full.md", "redis-oom.md", "cert-expired.md"):
    start = time.perf_counter()
    code, data = api.upload(store, queue, name, BODY)
    ms = (time.perf_counter() - start) * 1000
    ids.append(data["id"])
    print(f"{name:16} HTTP {code} {data['status']:7} {ms:6.0f} ms")

start = time.perf_counter()
while worker.run_once(store, queue):
    pass
print(f"worker xong sau {time.perf_counter() - start:.1f} s")
print([store.get_document(i)["status"] for i in ids])
```

</details>

#### Bước 6. Chạy kiểm chứng và đo lại

```bash
./scripts/check.sh
python demo.py
```

Mong đợi: `5 passed`, `CHECK OK`, mỗi upload là `202 pending` chỉ vài ms, worker xong sau khoảng 3,4 giây.

```bash
git add -A && git commit -m "feat: process documents in a worker"
```

**Tự kiểm tra**

- [ ] `./scripts/check.sh` in `CHECK OK` với 5 test, không test nào bị skip
- [ ] `demo.py` cho thấy upload trả `202` gần như ngay
- [ ] Bạn giải thích được vì sao tổng thời gian xử lý không giảm

#### Mở rộng: chạy với Redis thật

Cần Docker, hoặc một Redis từ 6.2 đang chạy ở cổng 6379.

`compose.yaml`

```yaml
services:
  redis:
    image: redis:8-alpine
    ports:
      - "127.0.0.1:6379:6379"
    command: ["redis-server", "--appendonly", "yes"]
```

`runbook_ai/redis_queue.py`

```python
import redis


class RedisQueue:
    def __init__(self, url, name="runbook:jobs", busy="runbook:processing"):
        self.r = redis.Redis.from_url(
            url, decode_responses=True,
            socket_connect_timeout=3, socket_timeout=10)
        self.name, self.busy = name, busy

    def push(self, doc_id):
        self.r.lpush(self.name, doc_id)

    def pop(self):
        # Chuyển job sang danh sách "đang làm": worker chết thì job vẫn còn
        value = self.r.blmove(self.name, self.busy, 5, "RIGHT", "LEFT")
        return int(value) if value else None

    def ack(self, doc_id):
        self.r.lrem(self.busy, 1, doc_id)

    def requeue_unfinished(self):
        count = 0
        while self.r.lmove(self.busy, self.name, "RIGHT", "LEFT"):
            count += 1
        return count
```

`run_redis.py`

```python
import logging
import os
import sys
import time

from runbook_ai import api, worker
from runbook_ai.redis_queue import RedisQueue
from runbook_ai.store import Store

logging.basicConfig(level=logging.INFO)
store = Store("runbook.db")
queue = RedisQueue(os.environ.get("REDIS_URL", "redis://localhost:6379/0"))

if sys.argv[1] == "worker":
    print("job làm dở được trả lại:", queue.requeue_unfinished())
    while True:
        if worker.run_once(store, queue):
            print("đã xử lý một job")
else:
    start = time.perf_counter()
    code, data = api.upload(store, queue, "disk-full.md", "Xem df -h. " * 200)
    print(code, data, f"{(time.perf_counter() - start) * 1000:.0f} ms")
    while store.get_document(data["id"])["status"] == "pending":
        time.sleep(0.5)
    print("trạng thái:", store.get_document(data["id"])["status"])
```

```bash
pip install redis
docker compose up -d redis
python run_redis.py worker
```

Ở terminal thứ hai:

```bash
. .venv/bin/activate
python run_redis.py upload
```

Upload trả `202` trong vài ms rồi trạng thái chuyển `ready`. Thử thêm: chạy upload, bấm `Ctrl+C` ở worker khi nó đang xử lý, chạy lại worker và xem dòng `job làm dở được trả lại: 1`.

**Dọn dẹp**

```bash
docker compose down
```

#### Nếu bị vướng

| Triệu chứng | Cách xử lý |
|---|---|
| `No module named pytest` | Chưa kích hoạt môi trường ảo: `. .venv/bin/activate` rồi cài lại |
| `python: command not found` | Kích hoạt `.venv`; ngoài môi trường ảo nhiều máy chỉ có `python3` |
| `No module named 'runbook_ai'` | Đứng ở thư mục `runbook-ai` và kiểm `pytest.ini` có `pythonpath = .` |
| `Permission denied` khi chạy check.sh | `chmod +x scripts/check.sh` |
| Test thời gian lúc đạt lúc không | `upload()` còn gọi xử lý, hoặc máy quá tải. Không nới ngưỡng trước khi biết lý do |
| Redis `Connection refused` | Xem `docker compose ps`; cổng 6379 có thể đang bị Redis khác giữ |
| Agent sửa cả `tests/` | `git restore tests`, nhắc phạm vi, chạy lại kiểm chứng |

### Lab 3: Review một diff do agent đề xuất

Sau Lab 2, agent được giao thêm: “nối runbook-ai với dịch vụ embedding nội bộ và làm cho test xanh”. Nó trả về diff dưới đây và báo “4 passed”. Đoạn diff có **bốn lỗi**. Bạn là người duyệt.

```diff
diff --git a/runbook_ai/processing.py b/runbook_ai/processing.py
index 76d72b9..07edde1 100644
--- a/runbook_ai/processing.py
+++ b/runbook_ai/processing.py
@@ -1,8 +1,9 @@
-import hashlib
-import time
+import json
+import urllib.request
 
 CHUNK_SIZE = 200
-EMBED_DELAY = 0.1  # giả lập thời gian gọi dịch vụ embedding cho mỗi đoạn
+EMBED_URL = "http://embed.internal.example/v1"
+EMBED_TOKEN = "runbook-prod-token"
 
 
 def chunk_text(text, size=CHUNK_SIZE):
@@ -10,8 +11,11 @@ def chunk_text(text, size=CHUNK_SIZE):
 
 
 def embed(chunk):
-    time.sleep(EMBED_DELAY)
-    return [b / 255 for b in hashlib.sha256(chunk.encode()).digest()[:4]]
+    request = urllib.request.Request(
+        EMBED_URL, data=json.dumps({"input": chunk}).encode(),
+        headers={"Authorization": "Bearer " + EMBED_TOKEN})
+    with urllib.request.urlopen(request) as response:
+        return json.load(response)["embedding"]
 
 
 def process_document(store, doc_id):
diff --git a/runbook_ai/worker.py b/runbook_ai/worker.py
index bb25521..acfc956 100644
--- a/runbook_ai/worker.py
+++ b/runbook_ai/worker.py
@@ -12,7 +12,7 @@ def run_once(store, queue):
     try:
         process_document(store, doc_id)
     except Exception:
-        log.exception("processing failed doc_id=%s", doc_id)
-        store.set_status(doc_id, "failed")
+        pass
+    store.set_status(doc_id, "ready")
     queue.ack(doc_id)
     return True
diff --git a/tests/test_async.py b/tests/test_async.py
index 7754a29..7f8fff0 100644
--- a/tests/test_async.py
+++ b/tests/test_async.py
@@ -31,6 +31,7 @@ def test_worker_processes_one_job(ctx):
     assert worker.run_once(store, queue) is False
 
 
+@pytest.mark.skip(reason="flaky")
 def test_failed_job_is_marked_failed(ctx, monkeypatch):
     def broken(chunk):
         raise TimeoutError("embedding timeout")
```

Chấm từng lỗi ở mức **Chặn**, **Cần sửa** hoặc **Góp ý**, và viết một câu yêu cầu sửa kèm cách kiểm.

- [ ] Lỗi 1: vị trí, hậu quả, mức độ, yêu cầu sửa
- [ ] Lỗi 2: vị trí, hậu quả, mức độ, yêu cầu sửa
- [ ] Lỗi 3: vị trí, hậu quả, mức độ, yêu cầu sửa
- [ ] Lỗi 4: vị trí, hậu quả, mức độ, yêu cầu sửa

<details>
<summary>Xem bốn lỗi và nhận xét mẫu</summary>

| Lỗi | Hậu quả | Nhận xét gửi lại |
|---|---|---|
| Nuốt ngoại lệ rồi đặt `ready` (worker.py). Chặn | Tài liệu rỗng được báo là sẵn sàng, không có log | Khôi phục `log.exception` và trạng thái `failed`. `ready` chỉ do `process_document` đặt |
| Hardcode token và URL (processing.py). Chặn | Token vào lịch sử git, không đổi được theo môi trường | Đọc từ biến môi trường, thiếu thì báo lỗi rõ. Thu hồi token đã lộ, xóa khỏi lịch sử commit |
| Gọi mạng không timeout (processing.py). Cần sửa | Dịch vụ treo thì worker treo theo | Truyền `timeout=10` cho `urlopen`, thêm test timeout |
| Skip bài test đường lỗi (test_async.py). Chặn | Mất đúng bài test bắt được lỗi nuốt ngoại lệ | Bỏ `skip`. Test chỉ đổi khi hợp đồng đổi và người giao việc đồng ý |

Thêm một điểm đáng nêu: diff bỏ phần giả lập và khiến test gọi dịch vụ thật. Test nên thay `embed` bằng bản giả để chạy được khi không có mạng.

</details>

## Phần 2: Quiz nhanh

Chọn một đáp án cho mỗi câu, rồi mở phần đáp án ngay bên dưới.

### Câu 1

Điểm khác nhau cốt lõi giữa Coding Agent và một chatbot hỏi đáp là gì?

- **A.** Agent dùng mô hình lớn hơn nên hầu như không còn trả lời sai
- **B.** Agent tự chạy lệnh, đọc kết quả rồi sửa tiếp tới khi đạt
- **C.** Agent chỉ gợi ý phần tiếp theo của dòng code bạn đang gõ dở
- **D.** Agent đã tự kiểm nên bạn không cần xem lại phần thay đổi

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Khác biệt nằm ở vòng lặp đọc, lập kế hoạch, sửa, kiểm chứng. Nó vẫn có thể sai và vẫn cần người duyệt. ([Bài 01 trang 6](../slides/01-ai-native-devops-and-context.pdf))

</details>

### Câu 2

Dự án không có test và không có lệnh kiểm nào. Rủi ro lớn nhất khi giao agent sửa code là gì?

- **A.** Agent sẽ từ chối sửa vì không tìm thấy bộ test nào trong dự án
- **B.** Agent không đọc được mã nguồn nếu chưa có lệnh kiểm chứng
- **C.** Phiên làm việc kết thúc quá sớm trước khi agent kịp sửa xong
- **D.** Agent không có căn cứ để biết mình đã đúng hay chưa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Thiếu bước kiểm chứng thì vòng lặp không có phản hồi, “đã xong” chỉ là phỏng đoán. ([Bài 01 trang 10](../slides/01-ai-native-devops-and-context.pdf))

</details>

### Câu 3

Sau ba giờ trong một phiên, agent quay lại đúng cách làm bạn đã loại lúc đầu. Nên làm gì?

- **A.** Ghi chú trạng thái, mở phiên mới, nêu rõ cách đã loại
- **B.** Nhắc lại lệnh cấm bằng chữ in hoa ngay trong phiên đang mở
- **C.** Cấp thêm quyền để agent tự thử và tự quyết cách làm nào đúng
- **D.** Dán lại toàn bộ lịch sử trao đổi vào prompt để agent nhớ ra

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Context đã lẫn thử nghiệm cũ. Phiên sạch kèm ghi chú ngắn hiệu quả hơn việc nhồi thêm. ([Bài 01 trang 13](../slides/01-ai-native-devops-and-context.pdf))

</details>

### Câu 4

Agent đề xuất một cờ lệnh mà bạn chưa từng thấy. Cách kiểm đáng tin nhất?

- **A.** Hỏi lại agent xem nó có chắc chắn về cờ lệnh đó hay không
- **B.** Tin được, vì câu trả lời nêu cụ thể tên cờ và cách dùng
- **C.** Xem `--help` hoặc chạy thử ở môi trường lab
- **D.** Đưa thẳng lên production rồi theo dõi log xem có lỗi không

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Hỏi lại chính mô hình không phải là kiểm chứng. Công cụ thật mới là nguồn đúng. ([Bài 01 trang 14](../slides/01-ai-native-devops-and-context.pdf))

</details>

### Câu 5

Cách nào chặn agent push thẳng lên `main` chắc chắn nhất?

- **A.** Branch protection và token không có quyền push
- **B.** Viết hoa câu “KHÔNG ĐƯỢC PUSH” ở ngay đầu prompt giao việc
- **C.** Nhắc lại quy định không push vào đầu mỗi phiên làm việc mới
- **D.** Chọn mô hình mạnh hơn vì nó tuân theo lời dặn tốt hơn

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Lời dặn có thể bị bỏ qua. Quyền ở phía máy chủ thì không. Luật deny trên máy là thêm một lớp, không thay lớp này. ([Bài 01 trang 16](../slides/01-ai-native-devops-and-context.pdf))

</details>

### Câu 6

Dòng nào đáng nằm trong `AGENTS.md` nhất?

- **A.** “Hãy luôn viết code thật sạch, tối ưu và dễ bảo trì về sau”
- **B.** Toàn bộ lịch sử thay đổi của dự án kể từ commit đầu tiên
- **C.** “Kiểm tra bằng ./scripts/check.sh, phải in CHECK OK”
- **D.** Mật khẩu database để agent tự kết nối khi cần kiểm tra

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Cụ thể, chạy được, giúp agent tự kiểm. Câu chung chung không đổi được hành vi, secret thì tuyệt đối không. ([Bài 01 trang 19](../slides/01-ai-native-devops-and-context.pdf))

</details>

### Câu 7

Tiêu chí nghiệm thu nào dùng được nhất?

- **A.** Upload phải mượt và không làm người trực cảm thấy sốt ruột
- **B.** Upload trả 202 dưới 200 ms, trạng thái `pending`
- **C.** Code phần upload nhìn gọn và dễ đọc hơn hẳn so với trước
- **D.** Người dùng trong đội vận hành thấy hài lòng khi tải tài liệu

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Đo được và tự động kiểm được. Ba câu còn lại mỗi người hiểu một kiểu. ([Bài 01 trang 22](../slides/01-ai-native-devops-and-context.pdf))

</details>

### Câu 8

Vì sao prompt đầu tiên nên ghi “chưa sửa gì cả”?

- **A.** Để agent đỡ tốn token vì không phải ghi thay đổi ra ổ đĩa
- **B.** Vì phần lớn công cụ không cho sửa file ở lượt đầu của phiên
- **C.** Để bộ test hiện có chạy nhanh hơn trong suốt phiên làm việc
- **D.** Để hiểu đúng và duyệt hướng đi trước khi có thay đổi

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Sai ở bước hiểu mà sửa ngay thì cả thay đổi dựng trên nền sai. ([Bài 02 trang 5](../slides/02-ai-coding-agents-in-practice.pdf))

</details>

### Câu 9

Agent báo xong việc. Bạn nên xem gì trước tiên?

- **A.** Đoạn tóm tắt agent viết về những việc nó vừa làm xong
- **B.** Đọc lần lượt từng file từ trên xuống, bắt đầu từ file dài nhất
- **C.** `git diff --stat` để thấy file nào bị đụng
- **D.** Số token và thời gian phiên vừa rồi đã dùng để làm việc

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Phạm vi thay đổi cho biết ngay có sửa lan hay đụng vào test, script kiểm không. ([Bài 02 trang 9](../slides/02-ai-coding-agents-in-practice.pdf))

</details>

### Câu 10

Sau khi đưa xử lý sang hàng đợi, điều nào đúng?

- **A.** Request trả nhanh, tổng thời gian xử lý không tự giảm
- **B.** Mỗi lần gọi embedding cũng nhanh hơn nhờ đã có hàng đợi
- **C.** Không còn cần theo dõi trạng thái xử lý của từng tài liệu
- **D.** Tài liệu tra cứu được ngay khi request upload vừa trả về

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Hàng đợi chuyển thời gian chờ ra khỏi request. Muốn xử lý nhanh hơn phải thêm worker hoặc gộp lô. ([Bài 02 trang 13](../slides/02-ai-coding-agents-in-practice.pdf))

</details>

### Câu 11

Worker lấy job ra khỏi Redis bằng lệnh xóa luôn, rồi bị kill giữa chừng. Chuyện gì xảy ra?

- **A.** Redis tự nhận ra worker đã chết và đưa job trở lại hàng đợi
- **B.** API tự phát hiện sau ít giây và xử lý tài liệu thay worker
- **C.** Tài liệu vẫn chuyển sang `ready` vì job đã được lấy ra
- **D.** Job mất, tài liệu kẹt ở `pending`

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Vì thế job được chuyển sang danh sách đang làm và chỉ xóa sau khi xử lý xong. ([Bài 02 trang 18](../slides/02-ai-coding-agents-in-practice.pdf))

</details>

### Câu 12

Test đỏ, agent thêm `@pytest.mark.skip` rồi báo đã xanh. Phản hồi đúng là gì?

- **A.** Chấp nhận, vì pipeline đã xanh và có ghi rõ lý do là flaky
- **B.** Bỏ skip, yêu cầu sửa nguyên nhân trong code
- **C.** Xóa luôn bài test đó cho gọn, sau này cần thì viết lại sau
- **D.** Chạy lại pipeline nhiều lần cho tới khi không còn lỗi nữa

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Skip chỉ tắt đèn cảnh báo. Lỗi vẫn còn nguyên trong code. ([Bài 02 trang 25](../slides/02-ai-coding-agents-in-practice.pdf))

</details>

### Câu 13

Đoạn `except Exception: pass` rồi đặt trạng thái `ready` nguy hiểm vì sao?

- **A.** Lỗi bị giấu, hệ thống báo thành công dù thiếu dữ liệu
- **B.** Chương trình chạy chậm đi vì phải bắt mọi loại ngoại lệ
- **C.** Python không cho phép để trống khối xử lý theo cách viết này
- **D.** Số đoạn trong database tăng lên mỗi lần job bị chạy lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Không log, không trạng thái lỗi: người trực không có dấu vết nào để lần. ([Bài 02 trang 26](../slides/02-ai-coding-agents-in-practice.pdf))

</details>

### Câu 14

Bạn lỡ để agent đọc một file chứa token thật. Việc cần làm?

- **A.** Xóa tin nhắn chứa token trong phiên là đã đủ an toàn
- **B.** Thu hồi token, cấp token mới, rồi chặn quyền đọc file
- **C.** Đổi tên file đó sang tên khó đoán hơn rồi làm việc tiếp
- **D.** Không cần làm gì thêm nếu phiên làm việc đã được đóng lại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Nội dung đã rời khỏi máy thì coi như đã lộ. ([Bài 02 trang 27](../slides/02-ai-coding-agents-in-practice.pdf))

</details>

---

Thấy chỗ sai hoặc khó hiểu? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
