# 免費 AI 短影音團隊

有哪家的金鑰，哪家就加入。只設定 Gemini 也能執行。

| 順序 | 服務 | 加入後的工作 | Secret 名稱 | 申請位置 |
|---|---|---|---|---|
| 1 | Google Gemini | 編劇、配音 | `GEMINI_API_KEY` | aistudio.google.com |
| 2 | Groq（不是 Grok） | Qwen 編劇、gpt-oss 匿名品管 | `GROQ_API_KEY` | console.groq.com/keys |
| 3 | Cloudflare | Llama 編劇、FLUX 分鏡圖 | `CLOUDFLARE_ACCOUNT_ID`、`CLOUDFLARE_API_TOKEN`（權限選 Workers AI） | dash.cloudflare.com |
| 4 | OpenRouter | 輪替的免費模型當編劇 | `OPENROUTER_API_KEY` | openrouter.ai |

ChatGPT、Grok 網頁版沒有免費 API，請用複製貼上的方式讓它們參加比稿。

## 設定（只做一次）
1. 在 GitHub 建立**私人**專案，放入這個資料夾的所有檔案，包括 `.github`。
2. 申請上表的金鑰。全部都不要綁定信用卡，也不要加值。
3. 在專案的 Settings → Secrets and variables → Actions，逐一新增 Repository secret。

金鑰只貼在 Secrets，不要貼進程式、Issue 或 AI 對話。

## 使用
Actions → 召集 AI 團隊 → Run workflow → 輸入題材。
成果在 `results/日期時間/`：劇本和評分、`voice.wav` 配音、`shot1` 到 `shot4` 分鏡圖。

## 注意
- 不要輸入個資、客戶資料或公司機密。部分免費服務會用你的內容改進產品。
- 額度用完時會跳過那一家，備註會寫原因。等額度重置再執行即可。
- 免費模型會更換。Llama 停用時，可在 `team.yml` 的 env 加上 `CLOUDFLARE_MODEL` 指定新型號。
