# AlipayHK 環保日常 AI 示範

## 部署
將成個 `original/` 資料夾拖入 https://app.netlify.com/drop （或任何靜態托管），就會有網址。

## 接駁 AI
預設已經用 `https://ai.bscecolab.com/alipayhk/advice/api/v1`（免 key、只用免費模型），部署後直接用得。以下只係想換其他 AI 先需要：
1. 打開 `#/chat` 或者 `#/ai`，撳右下角藍色 ⚙ 掣
2. 填 API 網址（OpenAI 兼容，例如 `https://openrouter.ai/api/v1`）、API Key、模型名
3. 撳「測試連線」→ 見到 ✓ 就撳「儲存並重新載入」

設定會存喺瀏覽器。亦可以用網址參數：`?ai_base=...&ai_key=...&ai_model=...#/chat`
AI 失敗時會自動用示範回覆。示範完記得換 key。
