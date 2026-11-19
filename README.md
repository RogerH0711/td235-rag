# TD 235 唱盤技師（RAG 對話機器人）

TAICA「生成式AI：文字與圖像生成的原理與實務」第七週作業：打造自己的 RAG 對話機器人。

用 Thorens TD 235 黑膠唱盤的原廠說明書當知識來源，可以用繁體中文問安裝、調整、保養與規格，回答會附上說明書頁碼與插圖位置。說明書沒寫的內容，機器人會直接說沒寫，不會自己猜。

- **Colab（RAG02，對話機器人）**：https://colab.research.google.com/drive/1xaXf3ZbpQBZZU-ZBNK1ZhHHMU-V8RCOw?usp=sharing
- 延伸專案：[td235-photo-assistant](https://github.com/RogerH0711/td235-photo-assistant)（拍照找零件與故障處）

## 執行

1. 在 Colab Secrets 新增名稱為 `Groq` 的 API key，並開啟存取權
2. 開啟上面的 RAG02 連結 →「執行階段 → 全部執行」，最後會出現 Gradio 介面

RAG02 會從公開網址下載 RAG01 匯出的 `rag-data.zip`，不需要手動上傳檔案，用 CPU 執行即可。

## 做法

| 步驟 | 內容 |
|---|---|
| OCR | 15 頁掃描 PDF 沒有文字層。只取英文欄位，用本機 VLM（`qwen3-vl:4b-instruct`）辨識，再逐頁人工校對 |
| 校正 | 說明書本身有 5 處印錯（例如針壓 1.5 mN 應為 15 mN），對照德、法文版後校正，內文標〔校正〕〔推斷〕 |
| 切分 | 依說明書章節一節一篇，共 11 篇，每篇記錄頁碼與對應插圖 |
| 檢索 | EmbeddingGemma 2 + FAISS `IndexFlatIP`，取前 3 篇 |
| 生成 | AIsuite 呼叫 `groq:openai/gpt-oss-120b`，人設為「TD 235 唱盤技師」 |

## 和課程範例不同的地方

- **檢索評估**：29 題中文問題對英文文件，top-1 22/29、top-3 27/29
- **跨語言實驗**：embedding 再加上中文標題反而比較差（top-1 20/29），所以只放英文原文
- **相似度門檻 0.62**：低於門檻就不呼叫 LLM，直接回答說明書沒有相關內容
- **有／無 RAG 並排對照**：在 Gradio 勾選後，RAG 與純 LLM 的回答左右並排。純 LLM 會編出「220 V ±10%」，說明書寫的是 100–240 V
- **頁碼與圖號由程式產生**，不依賴模型

詳細說明見 [`docs/submission.md`](docs/submission.md)，檢索評估見 [`docs/retrieval-eval.md`](docs/retrieval-eval.md)。

## 檔案

| 路徑 | 說明 |
|---|---|
| `RAG01.ipynb` | 讀取說明書 TXT → 向量化 → FAISS 索引 → 匯出 `rag-data.zip`，含檢索評估 |
| `RAG02.ipynb` | 下載 `rag-data.zip` → 檢索 → LLM → Gradio 對話（繳交的 Colab 就是這支） |
| `ocr/` | OCR 母本與中文標題、練習問題標註 |
| `docs_txt/`、`td235-docs.zip` | 依章節切好的 11 篇 TXT |
| `tools/` | `make_docs.py`（母本 → TXT）、`render_pages.py`（PDF 轉圖） |
| `reference/` | 課程提供的範例 notebook |
| `docs/` | 繳交說明、檢索評估、AI 使用紀錄、截圖 |
| `HANDOFF.md`、`CLAUDE.md` | 開發過程中和 Claude Code 協作用的交接與規則文件 |

## 授權

說明書內容版權屬於 Thorens，`reference/` 屬於課程，這兩部分只供課程學習使用，因此本 repo 沒有附開源授權。
