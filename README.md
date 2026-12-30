# batch-llm-caller

[Open the live tool on GitHub Pages](https://miyuki1952.github.io/batch-llm-caller/)

A zero-dependency, single-page browser tool for batch-calling any OpenAI-compatible Chat Completions API (`/v1/chat/completions`) from a text/CSV file or an image, and exporting all responses to CSV.

一个零依赖、纯前端单页工具：通过浏览器批量调用任意 OpenAI 兼容的 `/v1/chat/completions` 接口（支持文本/CSV 逐行批处理或单张图片识别），并将结果导出为 CSV。

## Features

- **Zero setup**: Open `index.html` locally or use the [GitHub Pages site](https://miyuki1952.github.io/batch-llm-caller/) directly—no build step or backend required.
- **OpenAI-compatible endpoints**: Works with local servers (e.g. LM Studio at `http://localhost:1234/v1/chat/completions`) as well as hosted providers (e.g. OpenRouter, Google AI Studio OpenAI-compatible endpoints).
- **Batch text processing**: Upload a `.txt` or `.csv` file (one prompt per line), or click **Run** without choosing a file to test with the included `sample-sentences.txt`.
- **Vision / image mode**: Upload a `.jpg`, `.jpeg`, or `.png` file to send an `image_url` prompt to a multimodal model (defaults to transcribing the image if the system prompt is blank).
- **Automatic rate-limit retry**: Retries HTTP `429` responses up to 3 times using the server's retry delay hint.
- **CSV export**: Displays side-by-side Input / Response cards and lets you download `results.csv` (`row_number,input,response`).

## Usage

1. Open [https://miyuki1952.github.io/batch-llm-caller/](https://miyuki1952.github.io/batch-llm-caller/) (or open `index.html` locally).
2. Edit the **System prompt** (pre-filled with a JSON named-entity-recognition example).
3. Select a **Prompt file** (`.txt`, `.csv`, `.jpg`, `.jpeg`, `.png`), or leave it empty to run `sample-sentences.txt`.
4. Configure **API URL**, **API Key** (optional for local endpoints like LM Studio), and **Model name**.
5. Click **Run**, inspect the live results, and click **Download CSV** to save `results.csv`.

## Privacy Note

All requests are sent directly from your browser to the API URL you specify. Your API key and input data are never stored or transmitted anywhere else by this page. When connecting to a local endpoint (such as LM Studio) from the hosted GitHub Pages site, make sure CORS is enabled on your local server—or open `index.html` locally.

## Files

- `index.html` — Complete standalone web application (HTML, CSS, JS).
- `sample-sentences.txt` — Five sample sentences for quick testing.
