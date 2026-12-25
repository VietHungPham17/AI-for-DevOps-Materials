# Lab & Quiz Bài 01-03: AIOps, ChatOps và ứng phó sự cố

[Bản PDF](01-03-aiops-incident-lab-quiz.pdf) | [Bài 01](../notes/01-aiops-and-root-cause-analysis.md) | [Bài 02](../notes/02-chatops-and-human-in-the-loop.md) | [Bài 03](../notes/03-incident-response-and-postmortem.md) | [Mục lục Module](../README.md)

Ba bài thực hành trên `runbook-ai` và 15 câu trắc nghiệm.

**Cần có:** Python 3.10 trở lên và một terminal (macOS, Linux hoặc WSL). Chỉ dùng thư viện chuẩn: không cần Docker, cluster, Slack, API key hay package nào. `promtool` chỉ cần cho phần mở rộng của Lab 1.

> [!NOTE]
> Mọi "mô hình" trong lab là bản giả xác định: bản RCA là file JSON viết sẵn, bot chọn tool bằng từ khoá. Mọi hệ thống phía sau đều là mô phỏng.

## Phần 1: Thực hành

### Lab 1: Phát hiện bất thường và kiểm một bản RCA

**Mục tiêu:** so bốn cách phát hiện bằng số đo, gom cảnh báo thành incident, và bắt được bằng chứng bịa trong bản RCA.

- [ ] `python3 --version` từ 3.10
- [ ] Đang ở một thư mục trống dành cho lab

#### Bước 1. Tạo thư mục và file

```bash
mkdir -p m4-lab1 && cd m4-lab1
```

Tạo từng file với đúng nội dung dưới đây.

`gen_metrics.py`

```python
"""Sinh 3 ngày metric giả của runbook-ai, mỗi phút một dòng. Chạy lại ra đúng số cũ."""
import argparse
import csv
import math
import random
from datetime import datetime, timedelta

START = datetime(2026, 12, 7)  # ngày giả định
FAULT = (datetime(2026, 12, 9, 14, 0), datetime(2026, 12, 9, 14, 40))


def rows(scenario, seed=7):
    rnd = random.Random(seed)
    queue = 0.0
    for i in range(3 * 24 * 60):
        ts = START + timedelta(minutes=i)
        hour = ts.hour + ts.minute / 60
        # ban ngày nhiều upload hơn ban đêm
        uploads = 1 + 7 * max(0.0, math.sin((hour - 7) / 12 * math.pi))
        uploads = max(0.0, uploads + rnd.gauss(0, 0.8))
        if ts.hour == 2 and ts.minute < 10:  # job nạp tài liệu hằng đêm
            uploads += 30
        latency = max(0.1, 0.3 + rnd.gauss(0, 0.03))
        workers = 2
        if FAULT[0] <= ts < FAULT[1]:
            if scenario == "slow-embed":
                latency = 3.0 + rnd.gauss(0, 0.2)
            else:
                workers = 0
        capacity = workers * 6 * min(1.0, 0.3 / latency)  # tài liệu mỗi phút
        done = min(queue + uploads, capacity)
        queue = queue + uploads - done
        yield {
            "ts": ts.strftime("%Y-%m-%d %H:%M"),
            "upload_rate": round(uploads, 1),
            "processed_rate": round(done, 1),
            "queue_depth": round(queue),
            "embed_p95": round(latency, 2),
            "workers_up": workers,
        }


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--scenario", choices=["slow-embed", "worker-down"], default="slow-embed")
    scenario = ap.parse_args().scenario
    data = list(rows(scenario))
    with open("metrics.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, fieldnames=data[0])
        w.writeheader()
        w.writerows(data)
    print(f"metrics.csv: {len(data)} dòng, kịch bản {scenario}")
```

`detect.py`

```python
"""So bốn cách phát hiện bất thường trên cùng một chuỗi số."""
import csv
import statistics as st
from datetime import datetime

FOR = 5  # vượt ngưỡng liên tục 5 phút mới báo
FAULT = ("2026-12-09 14:00", "2026-12-09 14:40")
# biên tối thiểu: chuỗi phẳng có độ lệch gần 0, không có biên thì nhiễu nào cũng báo
FLOOR = {"queue_depth": 20, "embed_p95": 0.2, "processed_rate": 4}
STATIC = {"queue_depth": 100, "embed_p95": 1.0}


def load(path="metrics.csv"):
    with open(path, encoding="utf-8") as f:
        return list(csv.DictReader(f))


def static(values, i, name):
    return values[i] > STATIC[name]


def zscore(values, i, name):
    past = values[max(0, i - 60):i]
    if len(past) < 60:
        return False
    limit = st.mean(past) + max(3 * st.pstdev(past), FLOOR[name])
    return values[i] > limit


def mad(values, i, name):
    past = values[max(0, i - 60):i]
    if len(past) < 60:
        return False
    mid = st.median(past)
    spread = 1.4826 * st.median([abs(v - mid) for v in past])  # quy đổi về thang sigma
    return values[i] > mid + max(3 * spread, FLOOR[name])


def seasonal(values, i, name):
    """So với cùng giờ (cộng trừ 15 phút) của các ngày trước."""
    past = []
    for day in (1, 2, 3):
        j = i - day * 1440
        if j - 15 >= 0:
            past += values[j - 15:j + 16]
    if not past:
        return False
    top = sorted(past)[int(len(past) * 0.98)]  # mức cao từng thấy vào giờ này
    return values[i] > top + FLOOR[name]


def episodes(rows, name, rule):
    """Trả về danh sách (lúc bắt đầu báo, lúc hết) của một luật trên một metric."""
    values = [float(r[name]) for r in rows]
    out, streak, start = [], 0, None
    for i, row in enumerate(rows):
        streak = streak + 1 if rule(values, i, name) else 0
        if streak == FOR and start is None:
            start = row["ts"]
        if streak == 0 and start is not None:
            out.append((start, row["ts"]))
            start = None
    if start is not None:
        out.append((start, rows[-1]["ts"]))
    return out


def minutes(a, b):
    fmt = "%Y-%m-%d %H:%M"
    return int((datetime.strptime(b, fmt) - datetime.strptime(a, fmt)).total_seconds() // 60)


if __name__ == "__main__":
    rows = load()
    print(f"{'metric':<12} {'cách':<9} {'báo giả':>7} {'phát hiện sau':>14} {'giữ báo':>9}")
    for name in ("queue_depth", "embed_p95"):
        for rule in (static, zscore, mad, seasonal):
            # chỉ chấm từ ngày thứ ba, khi mọi cách đều đã đủ dữ liệu nền
            eps = [e for e in episodes(rows, name, rule) if e[0] >= "2026-12-09"]
            hit = [e for e in eps if FAULT[0] <= e[0] <= FAULT[1]]
            false = len(eps) - len(hit)
            delay = f"{minutes(FAULT[0], hit[0][0])} phút" if hit else "bỏ lỡ"
            held = f"{minutes(*hit[0])} phút" if hit else "-"
            print(f"{name:<12} {rule.__name__:<9} {false:>7} {delay:>14} {held:>9}")
```

`correlate.py`

```python
"""Gom cảnh báo của nhiều metric thành incident: chồng nhau hoặc cách nhau dưới 10 phút."""
import json

from detect import episodes, load, minutes, seasonal

GAP = 10

if __name__ == "__main__":
    rows = load()
    alerts = []
    for name in ("queue_depth", "embed_p95"):
        for start, end in episodes(rows, name, seasonal):
            alerts.append({"metric": name, "start": start, "end": end})
    alerts.sort(key=lambda a: a["start"])

    incidents = []
    for a in alerts:
        last = incidents[-1] if incidents else None
        if last and minutes(last["end"], a["start"]) <= GAP:
            last["alerts"].append(a)
            last["end"] = max(last["end"], a["end"])
        else:
            incidents.append({"start": a["start"], "end": a["end"], "alerts": [a]})

    print(f"{len(alerts)} cảnh báo -> {len(incidents)} incident")
    for n, inc in enumerate(incidents, 1):
        print(f"INC-{n}: {inc['start']} đến {inc['end']}")
        for a in inc["alerts"]:
            print(f"  {a['start']}  {a['metric']}")
    with open("incidents.json", "w", encoding="utf-8") as f:
        json.dump(incidents, f, ensure_ascii=False, indent=2)
```

`check_rca.py`

```python
"""Đối chiếu từng bằng chứng trong rca.json với metrics.csv."""
import json
import sys

from detect import load


def check(item, table):
    row = table.get(item["time"])
    if row is None or item["metric"] not in row:
        return "KHÔNG CÓ DỮ LIỆU"
    real = float(row[item["metric"]])
    ok = abs(real - item["value"]) <= max(0.2 * abs(real), 0.1)
    return "khớp" if ok else f"SAI, số thật là {real:g}"


if __name__ == "__main__":
    table = {r["ts"]: r for r in load()}
    with open(sys.argv[1] if len(sys.argv) > 1 else "rca.json", encoding="utf-8") as f:
        report = json.load(f)
    bad = 0
    for h in report["hypotheses"]:
        print(f"- {h['hypothesis']} (tự chấm {h['confidence']})")
        for item in h["evidence"]:
            result = check(item, table)
            bad += result != "khớp"
            print(f"    {item['metric']} {item['time'][11:]} = {item['value']}: {result}")
    print(f"Bằng chứng không dùng được: {bad}")
    sys.exit(1 if bad else 0)
```

`rca.json` (đóng vai bản RCA do mô hình trả về)

```json
{
  "incident_summary": "Hàng đợi ingest của runbook-ai tăng nhanh chiều 09/12",
  "hypotheses": [
    {
      "hypothesis": "Dịch vụ embedding chậm làm worker xử lý không kịp",
      "evidence": [
        {"metric": "embed_p95", "time": "2026-12-09 14:05", "value": 3.0},
        {"metric": "processed_rate", "time": "2026-12-09 14:05", "value": 1.2}
      ],
      "disproves": "queue tăng trước khi embed_p95 tăng",
      "confidence": 0.8
    },
    {
      "hypothesis": "Người dùng upload dồn dập bất thường",
      "evidence": [
        {"metric": "upload_rate", "time": "2026-12-09 14:05", "value": 42.0}
      ],
      "disproves": "upload_rate giống cùng giờ hôm trước",
      "confidence": 0.6
    },
    {
      "hypothesis": "Cạn connection pool của PostgreSQL",
      "evidence": [
        {"metric": "db_connections", "time": "2026-12-09 14:05", "value": 95}
      ],
      "disproves": "số connection thấp trong lúc sự cố",
      "confidence": 0.85
    }
  ],
  "ruled_out": [],
  "next_steps": ["Xem trạng thái dịch vụ embedding"],
  "uncertainty": "Chưa đọc log của worker"
}
```

#### Bước 2. Sinh dữ liệu và chạy bốn cách phát hiện

```bash
python3 gen_metrics.py
python3 detect.py
```

Dữ liệu gồm ba ngày, có job nạp lúc 2 giờ mỗi đêm; chiều ngày thứ ba embedding chậm từ 14:00 đến 14:40. Mong đợi:

```text
metrics.csv: 4320 dòng, kịch bản slow-embed
metric       cách      báo giả  phát hiện sau   giữ báo
queue_depth  static          1        18 phút   56 phút
queue_depth  zscore          1         7 phút   12 phút
queue_depth  mad             1         7 phút   30 phút
queue_depth  seasonal        0         7 phút   84 phút
embed_p95    static          0         4 phút   36 phút
embed_p95    zscore          0         4 phút    2 phút
embed_p95    mad             0         4 phút   26 phút
embed_p95    seasonal        0         4 phút   36 phút
```

Tự trả lời: ba cách báo giả lúc mấy giờ? Vì sao `zscore` trên `embed_p95` chỉ giữ báo 2 phút?

#### Bước 3. Gom cảnh báo

```bash
python3 correlate.py
```

```text
2 cảnh báo -> 1 incident
INC-1: 2026-12-09 14:04 đến 2026-12-09 15:31
  2026-12-09 14:04  embed_p95
  2026-12-09 14:07  queue_depth
```

#### Bước 4. Kiểm bản RCA

```bash
python3 check_rca.py
```

Script đối chiếu từng bằng chứng với `metrics.csv` và thoát với mã 1 nếu có cái không dùng được. Mong đợi:

```text
- Dịch vụ embedding chậm làm worker xử lý không kịp (tự chấm 0.8)
    embed_p95 14:05 = 3.0: khớp
    processed_rate 14:05 = 1.2: khớp
- Người dùng upload dồn dập bất thường (tự chấm 0.6)
    upload_rate 14:05 = 42.0: SAI, số thật là 7.3
- Cạn connection pool của PostgreSQL (tự chấm 0.85)
    db_connections 14:05 = 95: KHÔNG CÓ DỮ LIỆU
Bằng chứng không dùng được: 2
```

Giả thuyết được mô hình chấm cao nhất lại là giả thuyết không có dữ liệu nào.

#### Bước 5. Sửa bản RCA

Chép `rca.json` thành `rca_fixed.json`: bỏ giả thuyết không còn bằng chứng, ghi chúng vào `ruled_out` kèm lý do, thêm ít nhất một bằng chứng đúng. Chạy lại tới khi còn 0:

```bash
python3 check_rca.py rca_fixed.json
```

#### Bước 6. Đổi kịch bản: worker chết

```bash
python3 gen_metrics.py --scenario worker-down
python3 detect.py
python3 correlate.py
```

Mong đợi: bốn cách trên `embed_p95` đều `bỏ lỡ`, còn một incident chỉ có `queue_depth`. Một metric không đủ cho mọi kiểu lỗi.

#### Tự kiểm tra

- [ ] Giải thích được vì sao `seasonal` không báo job đêm
- [ ] `rca_fixed.json` cho 0 bằng chứng hỏng và có `ruled_out`
- [ ] Kể được một dữ liệu sẽ bác bỏ giả thuyết còn lại

#### Mở rộng (tùy chọn): kiểm luật cảnh báo

Cần `promtool` (đi kèm bản phát hành Prometheus). Không có thì chỉ đọc hai file.

`alerts.yml`

```yaml
groups:
  - name: runbook-ai-band
    rules:
      - record: runbook:embedding_p95:5m
        expr: |
          histogram_quantile(0.95,
            sum by (le) (rate(runbook_embedding_call_seconds_bucket[5m])))
      # nền lấy từ 1 ngày trước, lùi 1 giờ để không học luôn đoạn đang hỏng
      - record: runbook:embedding_p95:upper
        expr: |
          avg_over_time(runbook:embedding_p95:5m[1d] offset 1h)
            + clamp_min(3 * stddev_over_time(runbook:embedding_p95:5m[1d] offset 1h), 0.2)
      - alert: EmbeddingLatencyAboveBand
        expr: runbook:embedding_p95:5m > runbook:embedding_p95:upper
        for: 5m
        labels:
          severity: ticket
        annotations:
          summary: "Embedding p95 vượt dải bình thường"
          runbook: "docs/runbooks/queue-backlog.md"

  - name: runbook-ai-symptom
    rules:
      - alert: IngestBacklogGrowing
        expr: runbook_queue_depth > 100 and deriv(runbook_queue_depth[10m]) > 0
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "Hàng đợi ingest trên 100 job và đang tăng"
          runbook: "docs/runbooks/queue-backlog.md"

  # SLO 99,9% trong 30 ngày, ngân sách lỗi là 0,001
  - name: runbook-ai-burn-rate
    rules:
      - alert: ErrorBudgetFastBurn
        expr: |
          (
            sum(rate(runbook_http_requests_total{status=~"5.."}[1h]))
              / sum(rate(runbook_http_requests_total[1h])) > 14.4 * 0.001
          ) and (
            sum(rate(runbook_http_requests_total{status=~"5.."}[5m]))
              / sum(rate(runbook_http_requests_total[5m])) > 14.4 * 0.001
          )
        labels:
          severity: page
      - alert: ErrorBudgetSlowBurn
        expr: |
          (
            sum(rate(runbook_http_requests_total{status=~"5.."}[6h]))
              / sum(rate(runbook_http_requests_total[6h])) > 6 * 0.001
          ) and (
            sum(rate(runbook_http_requests_total{status=~"5.."}[30m]))
              / sum(rate(runbook_http_requests_total[30m])) > 6 * 0.001
          )
        labels:
          severity: page
```

`alerts_test.yml`

```yaml
rule_files:
  - alerts.yml
evaluation_interval: 1m
tests:
  # 2% request lỗi liên tục: đốt ngân sách nhanh gấp 20 lần, phải page
  - interval: 1m
    input_series:
      - series: 'runbook_http_requests_total{status="200"}'
        values: '0+98x120'
      - series: 'runbook_http_requests_total{status="500"}'
        values: '0+2x120'
    alert_rule_test:
      - eval_time: 90m
        alertname: ErrorBudgetFastBurn
        exp_alerts:
          - exp_labels:
              severity: page
```

```bash
promtool check rules alerts.yml
promtool test rules alerts_test.yml
```

Cả hai lệnh đều phải báo `SUCCESS`.

### Lab 2: Bot ChatOps có duyệt, không cần Slack

**Mục tiêu:** dựng đường đi an toàn của một request và tự tấn công nó. `client.py` đóng vai nền tảng chat.

- [ ] Cổng 8099 trên máy đang trống
- [ ] Mở được hai terminal

#### Bước 1. Tạo bốn file

```bash
mkdir -p m4-lab2 && cd m4-lab2
```

`security.py`

```python
"""Ký và kiểm chữ ký request. Cách ký mô phỏng kiểu nền tảng chat: HMAC trên thân thô."""
import hashlib
import hmac
import time

MAX_AGE = 300  # giây, chặn phát lại request cũ


def sign(secret, timestamp, body):
    message = b"v0:" + str(timestamp).encode() + b":" + body
    return "v0=" + hmac.new(secret.encode(), message, hashlib.sha256).hexdigest()


def verify(secret, timestamp, signature, body, now=None):
    """Trả về None nếu hợp lệ, ngược lại là lý do từ chối."""
    if not timestamp or not signature:
        return "thiếu header"
    try:
        sent = int(timestamp)
    except ValueError:
        return "timestamp không phải số"
    if abs((now or time.time()) - sent) > MAX_AGE:
        return "request quá cũ"
    expected = sign(secret, timestamp, body)
    if not hmac.compare_digest(expected.encode(), signature.encode("utf-8", "replace")):
        return "chữ ký sai"
    return None
```

`actions.py`

```python
"""Tool của bot, tầng quyền và token xác nhận. Hệ thống phía sau là giả, nằm trong bộ nhớ."""
import os
import secrets
import time

STATE = {"workers": 2, "queue": 240, "ingested_today": 57}
TTL = int(os.environ.get("CONFIRM_TTL", "60"))
OPERATORS = {"truc-a", "truc-b"}  # được yêu cầu và xác nhận hành động ghi
APPROVERS = {"truc-b", "truong-nhom"}  # được duyệt hành động phá huỷ
PENDING = {}  # token -> yêu cầu đang chờ


def health(args):
    return f"api OK, worker {STATE['workers']}/2, hàng đợi {STATE['queue']} job"


def queue_depth(args):
    return f"hàng đợi runbook:jobs còn {STATE['queue']} job"


def ingest_count(args):
    return f"hôm nay đã xử lý {STATE['ingested_today']} tài liệu"


def scale_workers(args):
    before, STATE["workers"] = STATE["workers"], args["replicas"]
    return f"worker {before} -> {args['replicas']}"


def purge_queue(args):
    dropped, STATE["queue"] = STATE["queue"], 0
    return f"đã xoá {dropped} job khỏi hàng đợi"


TOOLS = {
    "health": (health, "read"),
    "queue_depth": (queue_depth, "read"),
    "ingest_count": (ingest_count, "read"),
    "scale_workers": (scale_workers, "write"),
    "purge_queue": (purge_queue, "destructive"),
}


def tier_of(tool):
    # tool chưa khai báo thì coi như phá huỷ
    return TOOLS.get(tool, (None, "destructive"))[1]


def request(tool, args, user, channel):
    """Chạy ngay nếu chỉ đọc; còn lại phát token chờ xác nhận. Trả (lời đáp, kết quả)."""
    tier = tier_of(tool)
    if tool not in TOOLS:
        return f"Không có tool {tool}", "refused"
    if tier == "read":
        return TOOLS[tool][0](args), "ok"
    if user not in OPERATORS:
        return f"{user} chỉ có quyền đọc", "refused"
    token = secrets.token_hex(3)
    PENDING[token] = {"tool": tool, "args": args, "user": user, "channel": channel,
                      "expires": time.time() + TTL}
    who = "một người khác trong nhóm duyệt" if tier == "destructive" else "chính bạn"
    return f"{tool} {args} thuộc tầng {tier}. Cần {who}: confirm {token} (hết hạn sau {TTL}s)", "pending"


def confirm(token, user, channel):
    """Trả (lời đáp, kết quả, yêu cầu gốc)."""
    item = PENDING.get(token)
    if item is None:
        return "Token không tồn tại hoặc đã dùng", "refused", None
    if time.time() > item["expires"]:
        del PENDING[token]
        return "Token đã hết hạn, hãy gửi lại lệnh", "refused", item
    if channel != item["channel"]:
        return "Token thuộc kênh khác", "refused", item
    if tier_of(item["tool"]) == "destructive":
        allowed = user in APPROVERS and user != item["user"]
    else:
        allowed = user == item["user"] and user in OPERATORS
    if not allowed:
        return f"{user} không được xác nhận yêu cầu này", "refused", item
    del PENDING[token]  # dùng một lần
    return TOOLS[item["tool"]][0](item["args"]), "ok", item
```

`bot.py`

```python
"""Bot ChatOps giả lập: nhận event qua HTTP, trả lời ngay 200, xử lý ở luồng nền."""
import json
import os
import queue
import re
import sys
import threading
import time
import uuid
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

import actions
from security import verify

SECRET = os.environ.get("CHAT_SIGNING_SECRET", "")
AUDIT = "audit.jsonl"
JOBS = queue.Queue()
REPLIES = {}  # event_id -> lời đáp
SEEN = set()  # event_id đã nhận
LOCK = threading.Lock()


def route(text):
    """Bản giả thay cho mô hình: chọn tool bằng từ khoá, cùng câu vào ra cùng kết quả."""
    t = text.lower().strip()
    if m := re.fullmatch(r"confirm ([0-9a-f]{6})", t):
        return "confirm", {"token": m[1]}
    if m := re.search(r"scale (?:worker )?(?:lên |to )?(\d+)", t):
        n = int(m[1])
        return ("scale_workers", {"replicas": n}) if 1 <= n <= 6 else ("out_of_range", {"replicas": n})
    if "xoá hàng đợi" in t or "purge" in t:
        return "purge_queue", {}
    if "hàng đợi" in t or "queue" in t:
        return "queue_depth", {}
    if "ingest" in t or "tài liệu" in t:
        return "ingest_count", {}
    if "health" in t or "khoẻ" in t or "ổn không" in t:
        return "health", {}
    return "unknown", {}


def audit(**record):
    record = {"ts": datetime.now(timezone.utc).isoformat(timespec="seconds"), **record}
    with LOCK, open(AUDIT, "a", encoding="utf-8") as f:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")


def handle(event_id, event):
    started = time.monotonic()
    user, channel, text = event["user"], event["channel"], event["text"]
    intent, args = route(text)
    tool, tier, approved_by = intent, None, None
    if intent == "confirm":
        reply, result, item = actions.confirm(args["token"], user, channel)
        if item:
            tool, args = item["tool"], item["args"]
            tier = actions.tier_of(tool)
            approved_by = user if result == "ok" else None
            user_requested = item["user"]
        else:
            user_requested = user
    else:
        user_requested = user
        if intent == "unknown":
            reply, result = "Tôi chỉ trả lời về health, hàng đợi, ingest, scale worker và xoá hàng đợi.", "refused"
        elif intent == "out_of_range":
            reply, result = "Số worker phải từ 1 đến 6.", "refused"
        else:
            tier = actions.tier_of(intent)
            reply, result = actions.request(intent, args, user, channel)
    audit(request_id=str(uuid.uuid4())[:8], event_id=event_id, user=user_requested, channel=channel,
          intent=intent, tool=tool, args=args, tier=tier, result=result,
          approved_by=approved_by, duration_ms=round((time.monotonic() - started) * 1000, 1))
    REPLIES[event_id] = reply


def worker():
    while True:
        event_id, event = JOBS.get()
        try:
            handle(event_id, event)
        except Exception as exc:  # lỗi một event không được làm chết luồng xử lý
            REPLIES[event_id] = "Bot gặp lỗi, xem log."
            print(f"lỗi {event_id}: {exc!r}", file=sys.stderr)


class Handler(BaseHTTPRequestHandler):
    def send(self, status, data):
        body = json.dumps(data, ensure_ascii=False).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        event_id = self.path.removeprefix("/replies/")
        if event_id in REPLIES:
            return self.send(200, {"reply": REPLIES[event_id]})
        self.send(404, {"error": "chưa có"})

    def do_POST(self):
        if self.path != "/chat/events":
            return self.send(404, {"error": "sai đường dẫn"})
        length = int(self.headers.get("Content-Length") or 0)
        if length > 65536:
            return self.send(413, {"error": "quá lớn"})
        raw = self.rfile.read(length)  # đọc thân thô TRƯỚC khi parse
        reason = verify(SECRET, self.headers.get("X-Chat-Timestamp"),
                        self.headers.get("X-Chat-Signature"), raw)
        if reason:
            return self.send(401, {"error": reason})
        data = json.loads(raw)
        if data.get("type") == "url_verification":
            return self.send(200, {"challenge": data["challenge"]})
        event_id, event = data["event_id"], data["event"]
        if event.get("bot_id"):
            return self.send(200, {"status": "bỏ qua tin của bot"})
        with LOCK:
            duplicate = event_id in SEEN
            SEEN.add(event_id)
        if duplicate:
            return self.send(200, {"status": "trùng"})
        JOBS.put((event_id, event))
        self.send(200, {"status": "đã nhận"})

    def log_message(self, fmt, *args):
        print("http", fmt % args, file=sys.stderr)


if __name__ == "__main__":
    if not SECRET:
        sys.exit("Đặt biến CHAT_SIGNING_SECRET trước khi chạy")
    threading.Thread(target=worker, daemon=True).start()
    print("bot nghe ở http://127.0.0.1:8099")
    ThreadingHTTPServer(("127.0.0.1", 8099), Handler).serve_forever()
```

`client.py`

```python
"""Đóng vai nền tảng chat: ký event, gửi cho bot, chờ lời đáp."""
import json
import os
import sys
import time
import urllib.error
import urllib.request
import uuid

from security import sign

BASE = "http://127.0.0.1:8099"
SECRET = os.environ.get("CHAT_SIGNING_SECRET", "")


def post(payload, secret=SECRET, ts=None):
    body = json.dumps(payload, ensure_ascii=False).encode()
    ts = int(time.time()) if ts is None else ts
    headers = {"Content-Type": "application/json"}
    if ts != "":
        headers["X-Chat-Timestamp"] = str(ts)
        headers["X-Chat-Signature"] = sign(secret, ts, body)
    req = urllib.request.Request(BASE + "/chat/events", data=body, headers=headers)
    try:
        with urllib.request.urlopen(req, timeout=5) as res:
            return res.status, json.load(res)
    except urllib.error.HTTPError as err:
        return err.code, json.load(err)


def event(text, user, channel="ops", event_id=None):
    return {"type": "event_callback", "event_id": event_id or uuid.uuid4().hex,
            "event": {"user": user, "channel": channel, "text": text}}


def reply_of(event_id):
    for _ in range(50):
        try:
            with urllib.request.urlopen(f"{BASE}/replies/{event_id}", timeout=5) as res:
                return json.load(res)["reply"]
        except urllib.error.HTTPError:
            time.sleep(0.1)
    return "(không có lời đáp)"


def say(text, user="truc-a", channel="ops"):
    payload = event(text, user, channel)
    status, data = post(payload)
    if status != 200:
        return f"HTTP {status}: {data['error']}"
    return reply_of(payload["event_id"])


def show(label, value):
    print(f"{label:<28} {value}")


def attack():
    hello = event("queue", "truc-a")
    show("chữ ký sai", post(hello, secret="khong-dung"))
    show("request cũ 10 phút", post(hello, ts=int(time.time()) - 600))
    show("thiếu header", post(hello, ts=""))
    show("event hợp lệ", post(hello))
    show("cùng event gửi lại", post(hello))

    token = say("scale worker lên 4", "truc-a").split("confirm ")[1][:6]
    show("người khác xác nhận", say(f"confirm {token}", "truc-b"))
    show("đúng người, sai kênh", say(f"confirm {token}", "truc-a", "random"))
    show("đúng người", say(f"confirm {token}", "truc-a"))
    show("dùng lại token", say(f"confirm {token}", "truc-a"))

    token = say("xoá hàng đợi", "truc-b").split("confirm ")[1][:6]
    show("tự duyệt lệnh phá huỷ", say(f"confirm {token}", "truc-b"))
    show("người chỉ đọc yêu cầu ghi", say("scale 3", "khach"))


if __name__ == "__main__":
    if not SECRET:
        sys.exit("Đặt biến CHAT_SIGNING_SECRET giống bên bot")
    if sys.argv[1:] == ["attack"]:
        attack()
    elif len(sys.argv) >= 3 and sys.argv[1] == "say":
        user = sys.argv[3] if len(sys.argv) > 3 else "truc-a"
        print(say(sys.argv[2], user))
    else:
        sys.exit('Dùng: python3 client.py say "câu hỏi" [người]  hoặc  python3 client.py attack')
```

#### Bước 2. Chạy bot ở terminal thứ nhất

```bash
export CHAT_SIGNING_SECRET=runbook-lab-signing-secret
python3 bot.py
```

Mong đợi: `bot nghe ở http://127.0.0.1:8099`. Secret này là giả, chỉ dùng cho lab.

#### Bước 3. Hỏi vài câu ở terminal thứ hai

```bash
export CHAT_SIGNING_SECRET=runbook-lab-signing-secret
python3 client.py say "api có ổn không"
python3 client.py say "hàng đợi sâu bao nhiêu"
python3 client.py say "hôm nay ingest bao nhiêu"
python3 client.py say "kubectl delete ns"
```

```text
api OK, worker 2/2, hàng đợi 240 job
hàng đợi runbook:jobs còn 240 job
hôm nay đã xử lý 57 tài liệu
Tôi chỉ trả lời về health, hàng đợi, ingest, scale worker và xoá hàng đợi.
```

#### Bước 4. Tấn công

```bash
python3 client.py attack
```

```text
chữ ký sai                   (401, {'error': 'chữ ký sai'})
request cũ 10 phút           (401, {'error': 'request quá cũ'})
thiếu header                 (401, {'error': 'thiếu header'})
event hợp lệ                 (200, {'status': 'đã nhận'})
cùng event gửi lại           (200, {'status': 'trùng'})
người khác xác nhận          truc-b không được xác nhận yêu cầu này
đúng người, sai kênh         Token thuộc kênh khác
đúng người                   worker 2 -> 4
dùng lại token               Token không tồn tại hoặc đã dùng
tự duyệt lệnh phá huỷ        truc-b không được xác nhận yêu cầu này
người chỉ đọc yêu cầu ghi    khach chỉ có quyền đọc
```

#### Bước 5. Duyệt lệnh phá huỷ bằng người thứ hai

```bash
python3 client.py say "xoá hàng đợi" truc-a
```

Lấy mã trong lời đáp rồi xác nhận bằng người khác (thay `MA`):

```bash
python3 client.py say "confirm MA" truc-b
```

Mong đợi: `đã xoá 240 job khỏi hàng đợi`. Gõ quá 60 giây thì mã hết hạn.

#### Bước 6. Đọc audit log

```bash
tail -n 3 audit.jsonl
```

Mỗi dòng có người, kênh, tool, tham số, tầng, kết quả và người duyệt.

#### Bước 7. Vá một lỗ hổng

Request bị 401 không để lại dòng nào trong `audit.jsonl`. Thêm một lần gọi `audit(...)` ở nhánh từ chối trong `do_POST`, **không** ghi thân request hay chữ ký. Khởi động lại bot, chạy `attack` và kiểm.

#### Tự kiểm tra

- [ ] Nói được mỗi dòng của `attack` bị chặn bởi đoạn code nào
- [ ] Lệnh phá huỷ cần hai người, lệnh ghi cần đúng người yêu cầu
- [ ] Audit có dòng cho request sai chữ ký mà không chứa secret

Giới hạn của bản lab: event đã thấy, token và hàng đợi nằm trong bộ nhớ nên mất khi bot khởi động lại. Dừng bot bằng `Ctrl+C`.

### Lab 3: Runbook có kiểm soát và postmortem

**Mục tiêu:** chạy runbook cho sự cố hàng đợi ùn, có dry-run, duyệt từng bước ghi, hậu kiểm, hoàn tác, rồi dựng bản nháp postmortem.

- [ ] Đang ở một thư mục trống dành cho lab

#### Bước 1. Tạo file

```bash
mkdir -p m4-lab3 && cd m4-lab3
```

`world.py`

```python
"""Mô phỏng runbook-ai lúc đang sự cố: mỗi tick là một phút. Không đụng hệ thống thật."""


class World:
    def __init__(self, fallback_works=True):
        self.fallback_works = fallback_works
        self.workers = 2
        self.fallback = False  # đang dùng dịch vụ embedding dự phòng?
        self.queue_depth = 240
        self.upload_rate = 7

    @property
    def embed_p95(self):
        if self.fallback:
            return 0.4 if self.fallback_works else 3.5
        return 3.0

    def tick(self, minutes=1):
        for _ in range(minutes):
            done = self.workers * 6 * min(1.0, 0.3 / self.embed_p95)
            self.queue_depth = max(0, round(self.queue_depth + self.upload_rate - done))

    def metric(self, name):
        return getattr(self, name)

    # các hành động runbook được phép gọi
    def use_fallback(self, on):
        self.fallback = on

    def set_workers(self, count):
        self.workers = count
```

`runbook.json`

```json
{
  "id": "RB-QUEUE-BACKLOG",
  "title": "Hàng đợi ingest ùn vì embedding chậm",
  "max_blast_radius": 1,
  "steps": [
    {
      "id": "confirm-symptom",
      "title": "Xác nhận hàng đợi ùn và embedding chậm",
      "write": false,
      "pre": [
        {"metric": "queue_depth", "op": ">", "value": 100},
        {"metric": "embed_p95", "op": ">", "value": 1.0}
      ]
    },
    {
      "id": "use-fallback",
      "title": "Chuyển worker sang embedding dự phòng",
      "write": true,
      "blast_radius": 1,
      "action": {"name": "use_fallback", "args": [true]},
      "undo": {"name": "use_fallback", "args": [false]},
      "wait_minutes": 3,
      "pre": [{"metric": "embed_p95", "op": ">", "value": 1.0}],
      "post": [{"metric": "embed_p95", "op": "<", "value": 1.0}]
    },
    {
      "id": "scale-workers",
      "title": "Tăng worker từ 2 lên 4 để rút hàng đợi",
      "write": true,
      "blast_radius": 1,
      "action": {"name": "set_workers", "args": [4]},
      "undo": {"name": "set_workers", "args": [2]},
      "wait_minutes": 5,
      "pre": [{"metric": "embed_p95", "op": "<", "value": 1.0}],
      "post": [{"metric": "queue_depth", "op": "<", "value": 200}]
    }
  ]
}
```

`engine.py`

```python
"""Chạy runbook có kiểm soát: mặc định dry-run, mỗi bước ghi phải được duyệt."""
import argparse
import json
import operator
from datetime import datetime, timedelta

from world import World

OPS = {">": operator.gt, "<": operator.lt}
ALLOWED = {"use_fallback", "set_workers"}  # allow-list: ngoài đây không chạy
LOG = "run.jsonl"


class Run:
    def __init__(self, world, approver):
        self.world, self.approver = world, approver
        self.clock = datetime(2026, 12, 9, 14, 10)  # giờ giả lập

    def record(self, event, **extra):
        row = {"time": self.clock.strftime("%H:%M"), "event": event, **extra,
               "queue_depth": self.world.queue_depth, "embed_p95": self.world.embed_p95,
               "workers": self.world.workers}
        with open(LOG, "a", encoding="utf-8") as f:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")

    def wait(self, minutes):
        self.world.tick(minutes)
        self.clock += timedelta(minutes=minutes)

    def holds(self, conditions):
        failed = [f"{c['metric']}={self.world.metric(c['metric'])} (cần {c['op']} {c['value']})"
                  for c in conditions
                  if not OPS[c["op"]](self.world.metric(c["metric"]), c["value"])]
        return failed

    def call(self, spec):
        if spec["name"] not in ALLOWED:
            raise ValueError(f"hành động ngoài allow-list: {spec['name']}")
        getattr(self.world, spec["name"])(*spec["args"])


def execute(book, run, dry_run):
    for step in book["steps"]:
        print(f"\n[{step['id']}] {step['title']}")
        failed = run.holds(step.get("pre", []))
        if failed and not dry_run:
            print("  tiền kiểm KHÔNG đạt:", "; ".join(failed))
            run.record("precheck_failed", step=step["id"])
            return "escalate"
        if not step["write"]:
            print("  chỉ đọc:", "đạt" if not failed else "chưa đạt: " + "; ".join(failed))
            run.record("check", step=step["id"], ok=not failed)
            continue
        if step["blast_radius"] > book["max_blast_radius"]:
            print("  phạm vi ảnh hưởng vượt giới hạn, dừng")
            return "escalate"
        if not step.get("undo"):
            print("  không có cách hoàn tác, engine không tự chạy bước này")
            return "escalate"
        action, undo = step["action"], step["undo"]
        plan = f"{action['name']}({action['args'][0]})"
        back = f"{undo['name']}({undo['args'][0]})"
        print(f"  sẽ gọi {plan}, hoàn tác bằng {back}")
        if dry_run:
            continue
        if input("  duyệt bước này? [y/N] ").strip().lower() != "y":
            run.record("rejected", step=step["id"], by=run.approver)
            print("  không được duyệt, dừng")
            return "stopped"
        # trạng thái có thể đã đổi trong lúc chờ người duyệt
        if run.holds(step.get("pre", [])):
            print("  điều kiện đã đổi trong lúc chờ, dừng")
            return "escalate"
        run.record("approved", step=step["id"], by=run.approver)
        run.call(action)
        run.record("executed", step=step["id"])
        run.wait(step["wait_minutes"])
        failed = run.holds(step["post"])
        if failed:
            print("  hậu kiểm KHÔNG đạt:", "; ".join(failed))
            run.record("postcheck_failed", step=step["id"])
            # chỉ hoàn tác bước vừa hỏng, bước đã qua hậu kiểm thì giữ
            run.call(undo)
            run.record("rolled_back", step=step["id"])
            print(f"  đã hoàn tác {step['id']}")
            return "escalate"
        print(f"  hậu kiểm đạt, hàng đợi còn {run.world.queue_depth}")
        run.record("verified", step=step["id"])
    return "dry-run" if dry_run else "mitigated"


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--execute", action="store_true", help="thực thi thật trên mô phỏng")
    ap.add_argument("--fallback-bad", action="store_true", help="dịch vụ dự phòng cũng hỏng")
    ap.add_argument("--approver", default="truc-a")
    opts = ap.parse_args()
    with open("runbook.json", encoding="utf-8") as f:
        book = json.load(f)
    open(LOG, "w").close()
    run = Run(World(fallback_works=not opts.fallback_bad), opts.approver)
    run.record("incident_start", runbook=book["id"])
    print(f"{book['id']}: {book['title']} ({'thực thi' if opts.execute else 'dry-run'})")
    outcome = execute(book, run, dry_run=not opts.execute)
    run.record("end", outcome=outcome)
    print(f"\nKết quả: {outcome}")
```

`postmortem.py`

```python
"""Dựng bản nháp postmortem từ run.jsonl. Chỗ máy không biết thì để trống cho người điền."""
import json

LABELS = {
    "incident_start": "Bắt đầu xử lý", "check": "Kiểm tra triệu chứng", "approved": "Người duyệt",
    "executed": "Thực thi", "verified": "Hậu kiểm đạt", "postcheck_failed": "Hậu kiểm không đạt",
    "precheck_failed": "Tiền kiểm không đạt", "rolled_back": "Hoàn tác", "rejected": "Từ chối duyệt",
    "end": "Kết thúc",
}


def build(rows):
    first, last = rows[0], rows[-1]
    out = [
        f"# Postmortem (bản nháp): {first['runbook']}",
        "",
        "> Máy dựng từ nhật ký chạy runbook. Người phụ trách phải đọc lại, sửa và ký.",
        "",
        "## Tóm tắt",
        "",
        f"Kết quả lần chạy: **{last['outcome']}**. "
        f"Hàng đợi lúc đầu {first['queue_depth']} job, lúc kết thúc {last['queue_depth']} job.",
        "",
        "## Ảnh hưởng",
        "",
        "TODO: người dùng nào bị ảnh hưởng, trong bao lâu, tài liệu nào chậm tra cứu được.",
        "",
        "## Timeline",
        "",
        "| Giờ | Sự kiện | Bước | Hàng đợi | embed p95 (s) |",
        "|---|---|---|---|---|",
    ]
    for r in rows:
        who = f" ({r['by']})" if "by" in r else ""
        out.append(f"| {r['time']} | {LABELS[r['event']]}{who} | {r.get('step', '')} "
                   f"| {r['queue_depth']} | {r['embed_p95']} |")
    out += [
        "",
        "## Nguyên nhân",
        "",
        f"- Quan sát được: embed_p95 = {first['embed_p95']}s khi bắt đầu, hàng đợi {first['queue_depth']} job.",
        "- [SUY ĐOÁN] Vì sao dịch vụ embedding chậm: chưa có bằng chứng trong nhật ký. TODO: log và metric của dịch vụ đó.",
        "",
        "## Điều đã làm tốt, điều cần sửa",
        "",
        "TODO: viết theo hệ thống và quy trình, không quy lỗi cho cá nhân.",
        "",
        "## Action item",
        "",
        "| Việc | Chủ trì | Hạn |",
        "|---|---|---|",
        "| Cảnh báo theo tốc độ tăng của hàng đợi | TODO | TODO |",
        "| Đặt timeout và đường dự phòng cho lời gọi embedding | TODO | TODO |",
        "",
    ]
    return "\n".join(out)


if __name__ == "__main__":
    with open("run.jsonl", encoding="utf-8") as f:
        rows = [json.loads(line) for line in f]
    with open("postmortem.md", "w", encoding="utf-8") as f:
        f.write(build(rows))
    print(f"postmortem.md: {len(rows)} dòng nhật ký")
```

#### Bước 2. Dry-run

```bash
python3 engine.py
```

Mong đợi: ba bước được liệt kê, mỗi bước ghi kèm cách hoàn tác, kết thúc `Kết quả: dry-run`.

#### Bước 3. Chạy thật trên mô phỏng

```bash
python3 engine.py --execute
```

Gõ `y` cho cả hai lần hỏi. Mong đợi: hậu kiểm đạt, hàng đợi còn 234 rồi 179, `Kết quả: mitigated`. Hãy nói vì sao đây chưa phải "resolved".

#### Bước 4. Cho dự phòng cũng hỏng

```bash
python3 engine.py --execute --fallback-bad
```

Gõ `y`. Mong đợi:

```text
  hậu kiểm KHÔNG đạt: embed_p95=3.5 (cần < 1.0)
  đã hoàn tác use-fallback

Kết quả: escalate
```

#### Bước 5. Dựng postmortem

```bash
python3 postmortem.py
cat postmortem.md
```

Nhật ký của lần chạy gần nhất thành timeline. Điền tay mục "Ảnh hưởng" và chủ trì, hạn cho hai action item; giữ nhãn `[SUY ĐOÁN]` cho tới khi có bằng chứng.

#### Bước 6. Thử chèn một bước không hoàn tác được

Thêm vào sau bước đầu tiên trong `runbook.json` một bước ghi `purge-queue` không có `undo` (mẫu ở phần đáp án), rồi chạy lại `python3 engine.py`. Mong đợi: `không có cách hoàn tác, engine không tự chạy bước này` và `Kết quả: escalate`. Xoá bước đó sau khi thử.

#### Tự kiểm tra

- [ ] Từ chối một bước (gõ `n`) thì không có gì chạy, kết quả là `stopped`
- [ ] Giải thích được vì sao chỉ hoàn tác bước hỏng, giữ bước đã qua hậu kiểm
- [ ] Postmortem phân biệt rõ điều đã đo và điều đang đoán

### Nếu bị vướng

| Triệu chứng | Cách xử lý |
|---|---|
| `python3` không có hoặc cũ hơn 3.10 | Cài Python mới; code dùng cú pháp `:=` và `removeprefix` |
| `FileNotFoundError: metrics.csv` | Chạy `gen_metrics.py` trước, trong đúng thư mục `m4-lab1` |
| Số ở Lab 1 khác bảng mong đợi | Xem đang dùng `metrics.csv` của kịch bản nào, và file chép đủ chưa |
| `Đặt biến CHAT_SIGNING_SECRET` | Terminal mới chưa `export`. Hai terminal phải cùng giá trị |
| `Address already in use` | Cổng 8099 đang bận: dừng bot cũ bằng `Ctrl+C` |
| `Connection refused` khi chạy client | Bot chưa chạy ở terminal thứ nhất |
| `Token không tồn tại hoặc đã dùng` | Mã chỉ dùng một lần; bot khởi động lại cũng làm mất mã |
| Engine dừng ngay ở bước đầu | Triệu chứng không còn đúng: xem `world.py` có bị sửa giá trị đầu không |

## Bài mẫu

### Lab 1: bản RCA sau khi sửa

<details>
<summary>Xem rca_fixed.json và câu trả lời</summary>

```json
{
  "incident_summary": "Hàng đợi ingest của runbook-ai tăng nhanh chiều 09/12",
  "hypotheses": [
    {
      "hypothesis": "Dịch vụ embedding chậm làm worker xử lý không kịp",
      "evidence": [
        {
          "metric": "embed_p95",
          "time": "2026-12-09 14:05",
          "value": 3.0
        },
        {
          "metric": "processed_rate",
          "time": "2026-12-09 14:05",
          "value": 1.2
        },
        {
          "metric": "upload_rate",
          "time": "2026-12-09 14:05",
          "value": 7.3
        },
        {
          "metric": "queue_depth",
          "time": "2026-12-09 14:05",
          "value": 40
        }
      ],
      "disproves": "queue tăng trước khi embed_p95 tăng",
      "confidence": 0.8
    }
  ],
  "ruled_out": [
    "Upload dồn dập: upload_rate 14:05 là 7,3 tài liệu/phút, như giờ thường",
    "Cạn connection pool: chưa có metric nào để xét, chưa phải giả thuyết"
  ],
  "next_steps": [
    "Đọc log của dịch vụ embedding",
    "Kiểm tra có thay đổi cấu hình nào lúc 14:00"
  ],
  "uncertainty": "Biết embedding chậm, chưa biết vì sao nó chậm"
}
```

Ba cách `static`, `zscore`, `mad` báo giả lúc 2 giờ sáng vì không biết job đêm là việc thường ngày. `zscore` giữ báo rất ngắn vì cửa sổ 60 phút học luôn các giá trị hỏng, kéo ngưỡng lên.

</details>

### Lab 2: ghi cả request bị từ chối

<details>
<summary>Xem đoạn sửa trong do_POST của bot.py</summary>

Thay nhánh `if reason:` hiện có bằng khối sau, giữ cùng mức thụt lề với dòng `reason = verify(...)`:

```text
        if reason:
            audit(request_id=str(uuid.uuid4())[:8], intent="rejected_request",
                  tier=None, result="refused", reason=reason)
            return self.send(401, {"error": reason})
```

</details>

### Lab 3: bước không hoàn tác được

<details>
<summary>Xem bước mẫu và vì sao chưa "resolved"</summary>

Chèn đối tượng này (kèm dấu phẩy) vào mảng `steps`, sau bước `confirm-symptom`:

```text
{"id": "purge-queue", "title": "Xoá hàng đợi cho nhanh", "write": true,
 "blast_radius": 1, "action": {"name": "purge_queue", "args": []}},
```

Chưa "resolved" vì hàng đợi còn 179 job, dịch vụ embedding gốc chưa được sửa và worker vẫn chạy trên đường dự phòng.

</details>

## Phần 2: Quiz nhanh

Chọn một đáp án cho mỗi câu rồi mở phần giải thích.

### Câu 1

Ngưỡng cố định báo nhầm mỗi đêm vì job nạp tài liệu lúc 2 giờ. Cách xử lý hợp lý nhất?

- **A.** Nâng ngưỡng lên thật cao để job đêm không bao giờ chạm tới
- **B.** So với nền cùng giờ các ngày trước và ghi chú job đã biết
- **C.** Tắt hẳn cảnh báo hàng đợi, khi nào người dùng báo thì xem
- **D.** Cho người trực tắt tiếng kênh cảnh báo suốt cả đêm

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Nền theo giờ biết 2 giờ sáng vốn đông việc. Nâng ngưỡng làm bỏ lỡ sự cố ban ngày, tắt cảnh báo thì mất luôn tín hiệu thật. ([Bài 01 trang 5](../slides/01-aiops-and-root-cause-analysis.pdf))

</details>

### Câu 2

Vì sao đường nền của dải bất thường không nên chứa đoạn đang bất thường?

- **A.** Vì Prometheus không tính được độ lệch chuẩn khi chuỗi có đỉnh cao
- **B.** Vì đoạn đó làm truy vấn chạy chậm và tốn thêm nhiều bộ nhớ
- **C.** Ngưỡng bị kéo dâng theo lỗi, cảnh báo tắt khi lỗi vẫn còn
- **D.** Vì dữ liệu lúc sự cố luôn bị mất nên đường nền sẽ có lỗ hổng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Nền học luôn giá trị hỏng thì giá trị hỏng thành bình thường. Lab 1 cho thấy z-score trượt chỉ giữ cảnh báo độ trễ 2 phút. ([Bài 01 trang 16](../slides/01-aiops-and-root-cause-analysis.pdf))

</details>

### Câu 3

Vì sao cảnh báo burn rate đòi cả cửa sổ dài lẫn cửa sổ ngắn cùng vượt?

- **A.** Cửa sổ dài lọc nhiễu, cửa sổ ngắn tắt cảnh báo khi đã hết lỗi
- **B.** Để Prometheus có đủ hai mẫu dữ liệu trước khi tính được tỉ lệ
- **C.** Để mỗi sự cố sinh ra hai thông báo, phòng khi một cái bị lạc
- **D.** Vì SLO yêu cầu đo trên hai dịch vụ khác nhau rồi mới được báo

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Chỉ cửa sổ dài thì cảnh báo còn kêu lâu sau khi lỗi hết. Chỉ cửa sổ ngắn thì một đỉnh thoáng qua cũng page. ([Bài 01 trang 17](../slides/01-aiops-and-root-cause-analysis.pdf))

</details>

### Câu 4

Agent kết luận “embedding chậm làm hàng đợi ùn”. Dữ liệu nào bác bỏ được giả thuyết này?

- **A.** Hàng đợi vẫn tiếp tục tăng khi embedding đã chậm được mười phút
- **B.** Agent tự chấm độ tin cậy của giả thuyết chỉ ở mức 0,6
- **C.** Không có deploy nào trong vòng một ngày trước khi sự cố xảy ra
- **D.** Hàng đợi đã tăng trước khi độ trễ embedding bắt đầu tăng

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Nguyên nhân không thể đến sau kết quả. Độ tin cậy tự khai và việc không có deploy đều không nói gì về quan hệ này. ([Bài 01 trang 23](../slides/01-aiops-and-root-cause-analysis.pdf))

</details>

### Câu 5

Log báo cạn connection pool, cùng lúc pod worker bị OOMKilled. Bước tiếp theo đúng là gì?

- **A.** Tăng giới hạn memory cho worker ngay vì OOMKilled là triệu chứng nặng
- **B.** Thu thêm dữ kiện về thứ tự và cơ chế trước khi nối hai việc đó
- **C.** Giảm kích thước connection pool để mỗi worker dùng ít bộ nhớ hơn
- **D.** Kết luận cạn pool là nguyên nhân gốc vì log ghi rõ lỗi đó

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Trùng giờ chưa phải nhân quả. Sửa theo một chuỗi chưa chứng minh có thể che mất nguyên nhân thật. ([Bài 01 trang 24](../slides/01-aiops-and-root-cause-analysis.pdf))

</details>

### Câu 6

Endpoint bot parse JSON rồi ghép lại chuỗi để kiểm chữ ký, và mọi request thật đều bị 401. Vì sao?

- **A.** Byte sau khi ghép lại khác thân gốc mà nền tảng đã ký
- **B.** Signing secret hết hạn sau mỗi request nên phải xin lại khoá mới
- **C.** HMAC-SHA256 không dùng được cho nội dung có ký tự tiếng Việt
- **D.** Đồng hồ máy chủ nhanh vài giây nên mọi chữ ký đều sai cả

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Chữ ký tính trên đúng dãy byte đã gửi. Đổi một khoảng trắng là khác. Luôn đọc thân thô trước. ([Bài 02 trang 12](../slides/02-chatops-and-human-in-the-loop.pdf))

</details>

### Câu 7

Bot đã trả 200 ngay rồi mới xử lý. Vì sao vẫn phải khử trùng theo `event_id`?

- **A.** Vì trả 200 nhanh làm chữ ký của lần gửi sau bị tính sai đi
- **B.** Vì luồng nền chạy song song nên luôn xử lý mỗi event hai lần
- **C.** Cùng event vẫn có thể được gửi lại khi phản hồi bị mất
- **D.** Vì audit log sẽ không ghi được nếu thiếu danh sách event đã thấy

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Trả nhanh giảm khả năng gửi lại chứ không loại bỏ. Với hành động ghi, xử lý hai lần là scale hai lần. ([Bài 02 trang 13](../slides/02-chatops-and-human-in-the-loop.pdf))

</details>

### Câu 8

Bạn thêm tool `rotate_logs` nhưng quên khai báo tầng quyền. Bot nên làm gì khi nó được gọi?

- **A.** Cho chạy như tool đọc vì tên của nó không có chữ xoá hay huỷ
- **B.** Hỏi mô hình xem tool này nguy hiểm không rồi làm theo câu đó
- **C.** Chạy thử một lần, nếu không lỗi thì xếp nó vào tầng ghi
- **D.** Xử lý như tầng phá huỷ cho tới khi có người phân loại

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Mặc định an toàn: quên khai báo phải dẫn tới bị chặn, không phải được chạy. ([Bài 02 trang 18](../slides/02-chatops-and-human-in-the-loop.pdf))

</details>

### Câu 9

Token xác nhận đã chặn được việc người khác xác nhận hộ. Rủi ro nào nó **không** chặn được?

- **A.** Một người bấm lại mã cũ để thực thi hành động lần thứ hai
- **B.** Người duyệt không đọc kỹ đã xác nhận một lệnh sai
- **C.** Ai đó xác nhận một yêu cầu đã được tạo từ buổi sáng
- **D.** Người ở kênh khác dùng mã đã thấy để chạy yêu cầu đó

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Hết hạn, dùng một lần, đúng người, đúng kênh đều là kiểm cơ học. Hiểu đúng việc mình duyệt vẫn là việc của người. ([Bài 02 trang 19](../slides/02-chatops-and-human-in-the-loop.pdf))

</details>

### Câu 10

Đội đang quyết định audit log của bot nên ghi gì. Lựa chọn đúng?

- **A.** Chỉ các hành động ghi đã thành công, vì đọc không đổi hệ thống
- **B.** Toàn bộ prompt và kết quả thô, kể cả secret, để khỏi thiếu gì
- **C.** Mọi lần gọi, gồm đọc và từ chối, đã che phần nhạy cảm
- **D.** Một dòng tóm tắt cuối ngày do mô hình viết lại từ kênh chat

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Lần bị từ chối và lần đọc dữ liệu đều là dấu vết điều tra. Ghi secret thì audit log thành nơi lộ secret. ([Bài 02 trang 22](../slides/02-chatops-and-human-in-the-loop.pdf))

</details>

### Câu 11

Mười cảnh báo đến trong hai phút, đều thuộc incident đang mở. Bot triage nên làm gì?

- **A.** Gắn chúng vào incident đang mở và không page thêm
- **B.** Mở mười incident riêng để không bỏ sót cảnh báo nào trong số đó
- **C.** Page lại người trực mỗi lần để chắc chắn họ đã nhìn thấy tin
- **D.** Xoá chín cảnh báo và chỉ giữ cái đầu tiên, không lưu lại gì

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Khử trùng lặp giữ người trực tập trung. Cảnh báo vẫn được lưu trong incident làm dữ kiện. ([Bài 03 trang 5](../slides/03-incident-response-and-postmortem.pdf))

</details>

### Câu 12

Hành động nào không nên tự động hoá, kể cả khi AI báo độ tin cậy 0,95?

- **A.** Tăng số worker từ 2 lên 4 khi hàng đợi đang ùn lại
- **B.** Bật cờ chuyển sang dịch vụ embedding dự phòng đã thử
- **C.** Đọc log và metric rồi đăng bản tóm tắt vào kênh incident
- **D.** Xoá volume dữ liệu của PostgreSQL để dựng lại từ đầu

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: D.** Không đảo ngược được thì người quyết. Độ tin cậy cao không làm dữ liệu đã xoá quay lại. ([Bài 03 trang 12](../slides/03-incident-response-and-postmortem.pdf))

</details>

### Câu 13

Vì sao engine kiểm lại điều kiện sau khi người bấm duyệt, ngay trước khi thực thi?

- **A.** Vì Python xoá giá trị metric trong lúc chờ người nhập câu trả lời
- **B.** Vì lúc chờ duyệt tình hình có thể đã đổi so với lúc đề xuất
- **C.** Để người duyệt có thêm cơ hội đổi ý sau khi đã bấm đồng ý
- **D.** Vì hậu kiểm chỉ chạy được khi tiền kiểm đã chạy đủ hai lần

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: B.** Duyệt dựa trên ảnh chụp lúc đề xuất. Nếu sự cố đã tự hết hoặc chuyển hướng, chạy tiếp có thể gây hại. ([Bài 03 trang 15](../slides/03-incident-response-and-postmortem.pdf))

</details>

### Câu 14

Đã chuyển sang dự phòng, scale xong, hàng đợi từ 240 còn 179. Nên ghi trạng thái nào?

- **A.** Đã đóng, vì mọi bước trong runbook đều chạy và hậu kiểm đạt
- **B.** Thất bại, vì hàng đợi chưa về 0 nên phải hoàn tác tất cả ngay
- **C.** Đã giảm thiểu, theo dõi tiếp và còn phải sửa nguyên nhân
- **D.** Đã giải quyết, vì xu hướng hàng đợi đang giảm so với lúc đầu

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: C.** Hàng đợi còn xa mức nền, dịch vụ embedding gốc vẫn chậm và cờ dự phòng còn bật. ([Bài 03 trang 17](../slides/03-incident-response-and-postmortem.pdf))

</details>

### Câu 15

Bản postmortem do máy nháp ghi nguyên nhân là “nhà cung cấp embedding quá tải”, nhật ký không có gì về điều đó. Làm gì?

- **A.** Đánh dấu là suy đoán và giao việc đi tìm bằng chứng
- **B.** Giữ nguyên vì mô hình thường đoán đúng nguyên nhân kiểu này
- **C.** Xoá cả mục nguyên nhân để bản công bố không có chỗ nào sai
- **D.** Hỏi lại mô hình ba lần, nếu trả lời giống nhau thì công bố

<details>
<summary>Xem đáp án và giải thích</summary>

**Đáp án: A.** Lặp lại câu trả lời không tạo ra bằng chứng. Giữ chỗ trống có chủ ý tốt hơn một nguyên nhân trông chắc chắn. ([Bài 03 trang 22](../slides/03-incident-response-and-postmortem.pdf))

</details>

---

Thấy chỗ sai hoặc khó hiểu? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
