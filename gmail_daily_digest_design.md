# 每天早上 9:00 抓取 Gmail（近三天未讀）並自動摘要的設計 + 執行指南

## 1) 目標
每天早上 **09:00** 自動執行：
1. 讀取 Gmail 近三天未讀信件。
2. 產出每封信的：
   - 重點摘要
   - 相關日期（寄件時間、信內提及日期）
   - 可能處理順序（Priority）
3. 以單一報表（Email / Slack / Notion）輸出，方便快速決策。

---

## 2) 系統架構

```text
[Scheduler]
   └─(每天 09:00 觸發)
      [Gmail Fetcher]
         └─ Gmail API query: is:unread newer_than:3d
      [Preprocessor]
         ├─ 取標題/寄件者/時間/內文
         └─ 去重、截斷、清理 HTML
      [Summarizer]
         └─ LLM 產出摘要 + 日期 + 優先度建議
      [Prioritizer]
         └─ 根據規則與 LLM 分數排序
      [Reporter]
         ├─ 產生 Markdown/HTML 報表
         └─ 寄送到 Email/Slack
      [State Store]
         └─ 記錄已處理 messageId，避免重複
```

---

## 3) Gmail 查詢條件
建議查詢字串：
- `is:unread newer_than:3d -category:promotions -category:social`

可依需求調整：
- 若不排除分類，移除 `-category:*`
- 若只看收件匣：加上 `in:inbox`

---

## 4) 優先順序邏輯（建議）

每封信可算一個 `priority_score`（0~100）：

- **緊急關鍵字**（+30）：`urgent`, `ASAP`, `今日`, `deadline`, `逾期`
- **寄件者權重**（+25）：主管/客戶/重要合作夥伴
- **日期緊迫性**（+25）：
  - 24 小時內到期 +25
  - 3 天內到期 +15
- **是否需回覆**（+10）：問題句、明確請求
- **是否含會議/付款/合約**（+10）

建議輸出分級：
- `P1`：>= 70（先處理）
- `P2`：40~69（今日處理）
- `P3`：< 40（可排後）

---

## 5) 每封信摘要輸出格式

```json
{
  "message_id": "...",
  "subject": "...",
  "from": "...",
  "received_at": "2026-05-09T08:10:00Z",
  "summary": "3~5 行重點",
  "dates_mentioned": ["2026-05-10", "2026-05-12 15:00"],
  "action_items": [
    "回覆客戶報價版本",
    "確認下週會議時間"
  ],
  "priority": "P1",
  "priority_reason": "明日截止且來自關鍵客戶"
}
```

---

## 6) 如何執行（最短路徑）

> 以下用 **Python 本機排程** 做範例，最快可在 30~60 分鐘完成第一版。

### Step 1：建立 Google Cloud 與 OAuth
1. 到 Google Cloud Console 建立專案。
2. 啟用 **Gmail API**。
3. 設定 OAuth 同意畫面（External / Internal 皆可）。
4. 建立 OAuth Client（Desktop App）。
5. 下載憑證檔，命名為 `credentials.json`。

### Step 2：準備專案
```bash
mkdir gmail-digest && cd gmail-digest
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib openai python-dateutil
```

### Step 3：建立 `main.py`
把下面最小可跑版本存成 `main.py`：

```python
from datetime import datetime
import base64
import os

from google.oauth2.credentials import Credentials
from google_auth_oauthlib.flow import InstalledAppFlow
from google.auth.transport.requests import Request
from googleapiclient.discovery import build

SCOPES = ["https://www.googleapis.com/auth/gmail.readonly"]
QUERY = "is:unread newer_than:3d -category:promotions -category:social"


def get_gmail_service():
    creds = None
    if os.path.exists("token.json"):
        creds = Credentials.from_authorized_user_file("token.json", SCOPES)

    if not creds or not creds.valid:
        if creds and creds.expired and creds.refresh_token:
            creds.refresh(Request())
        else:
            flow = InstalledAppFlow.from_client_secrets_file("credentials.json", SCOPES)
            creds = flow.run_local_server(port=0)
        with open("token.json", "w", encoding="utf-8") as f:
            f.write(creds.to_json())

    return build("gmail", "v1", credentials=creds)


def extract_text(payload):
    parts = payload.get("parts", [])
    if not parts:
        data = payload.get("body", {}).get("data")
        if not data:
            return ""
        return base64.urlsafe_b64decode(data).decode("utf-8", errors="ignore")

    texts = []
    for p in parts:
        mime = p.get("mimeType", "")
        if mime == "text/plain":
            data = p.get("body", {}).get("data")
            if data:
                texts.append(base64.urlsafe_b64decode(data).decode("utf-8", errors="ignore"))
    return "\n".join(texts)


def summarize_mock(subject, sender, body):
    # 先用 mock，後續可替換成 OpenAI API
    body_short = body.strip().replace("\n", " ")[:160]
    return {
        "summary": f"主旨：{subject}；寄件者：{sender}；內容重點：{body_short}",
        "dates_mentioned": [],
        "priority": "P2",
        "priority_reason": "預設中優先，待規則/模型補強"
    }


def run_once():
    service = get_gmail_service()
    res = service.users().messages().list(userId="me", q=QUERY, maxResults=50).execute()
    messages = res.get("messages", [])

    print(f"[{datetime.utcnow().isoformat()}Z] unread(last 3d): {len(messages)}")

    for m in messages:
        raw = service.users().messages().get(userId="me", id=m["id"], format="full").execute()
        headers = {h["name"]: h["value"] for h in raw.get("payload", {}).get("headers", [])}

        subject = headers.get("Subject", "(No Subject)")
        sender = headers.get("From", "(Unknown)")
        date = headers.get("Date", "")
        body = extract_text(raw.get("payload", {}))

        summary = summarize_mock(subject, sender, body)

        print("-" * 80)
        print(f"Subject: {subject}")
        print(f"From: {sender}")
        print(f"Date: {date}")
        print(f"Summary: {summary['summary']}")
        print(f"Priority: {summary['priority']} ({summary['priority_reason']})")


if __name__ == "__main__":
    run_once()
```

### Step 4：先手動執行一次
```bash
python main.py
```
首次會跳瀏覽器做 OAuth，成功後會產生 `token.json`。

### Step 5：每天 09:00 自動跑（Linux crontab）
```bash
crontab -e
```
加入：
```cron
0 9 * * * cd /path/to/gmail-digest && /path/to/gmail-digest/.venv/bin/python main.py >> digest.log 2>&1
```

### Step 6：驗證
- 看 `digest.log` 是否每天 09:00 有執行記錄。
- 確認輸出信件數是否符合 Gmail 近三天未讀狀態。

---

## 7) 雲端排程方式（擇一）

### A. 雲端（推薦）
- **Google Cloud Scheduler + Cloud Run / Cloud Functions**
- 優點：穩定、免維護常駐主機

Cron（台北 09:00）：
- `0 9 * * *`（時區設為 `Asia/Taipei`）

### B. 主機本地
- Linux `crontab`
- `0 9 * * * /usr/bin/python3 /app/main.py`

---

## 8) 安全與權限

- OAuth scope 最小化：
  - `https://www.googleapis.com/auth/gmail.readonly`
- 憑證放 Secret Manager（不要寫進程式碼）
- 記錄最少必要資料（避免長期儲存完整信件）
- 報表若含敏感內容，建議只提供摘要與連結

---

## 9) 失敗重試與監控

- Gmail API 失敗：exponential backoff（1s/2s/4s）
- 任務失敗通知：Slack webhook / Email alert
- Log 必記：
  - 執行時間
  - 拉取信件數
  - 成功摘要數
  - 失敗 messageId

---

## 10) 最小可行版本（MVP）

第一版先做：
1. 每天 09:00 抓 `is:unread newer_than:3d`
2. 逐封摘要（摘要 + 日期 + priority）
3. 輸出一封每日 Digest 到自己信箱

第二版再加：
- 自動標籤（如 `AI-Summarized`）
- 自動建立待辦（Todoist/Notion/Jira）
- 多語言摘要與部門分類

