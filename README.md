# feature_article

本專案包含《Claude Skills 初心者指南》的 Markdown 摘要與教學簡報。

專案開發與內容維護規範請參閱 `AGENTS.md`。

## 產出物

- `Claude-Skills-初心者指南-摘要.md`：文章重點摘要
- `Claude-Skills-初心者指南-簡報.pptx`：提供給 Claude Skills 初學者的分享簡報

## Python 執行環境

本次僅以 Python 擷取 PDF 文字與建立檢查用縮圖，所有 Python 指令皆由 `uv` 管理臨時執行環境，未直接使用系統 Python，也未在專案中建立永久虛擬環境。

使用的指令形式如下：

```bash
uv run --with pypdf python -c '<PDF 文字擷取程式>'
uv run --with pillow --with pdf2image python <create_montage.py> <參數>
```

簡報本身依 Presentations 工作流程，以 JavaScript 與 `@oai/artifact-tool` 產生，並經全頁渲染及版面檢查。
