# Simple Chatbot

A single-file HTML chatbot with a clean, classic UI. Connects to any OpenAI-compatible chat completions API, streams responses in real time, and renders Markdown.

## Features

- **Single file** — just `chatbot.html`, no build step, no dependencies
- **Streaming responses** — tokens render as they arrive via Server-Sent Events
- **Markdown rendering** — headings, bold/italic, inline code, fenced code blocks, lists, blockquotes, links
- **OpenAI-compatible** — works with OpenAI directly, or any provider that mirrors the `/chat/completions` endpoint (Ollama, vLLM, OpenRouter, LM Studio, etc.)
- **Configurable in the UI** — set Base URL, API key, and model name from a settings panel, no code edits needed
- **Stop generating** — abort a streaming response mid-reply
- **Clear conversation** — reset the chat history

## Getting Started

1. Open `chatbot.html` in any modern browser (double-click it, or drag it into a browser window).
2. Click the gear icon in the top right to open **Settings**.
3. Fill in:
   - **Base URL** — the API root, e.g. `https://api.openai.com/v1` (no trailing slash, no `/chat/completions`)
   - **API Key** — your provider's API key
   - **Model** — the model name, e.g. `gpt-4o-mini`
4. Click **Save**, then type a message and press **Enter**.

That's it — no installation, no server required.

## Usage Notes

- **Enter** sends a message; **Shift+Enter** inserts a newline.
- The **stop button** appears while a response is streaming — click it to abort the request.
- The **trash icon** clears the current conversation.
- Settings are kept in memory for the current browser session only — they reset on page reload (see [Limitations](#limitations)).

## Using a Different Provider

Any backend that implements OpenAI's `/v1/chat/completions` streaming format will work. Examples:

| Provider | Base URL example |
|---|---|
| OpenAI | `https://api.openai.com/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| Ollama (local) | `http://localhost:11434/v1` |
| LM Studio (local) | `http://localhost:1234/v1` |
| vLLM (self-hosted) | `http://<your-host>:8000/v1` |
| AI pipe | `https://aipipe.org/openai/v1` |

For local providers, make sure the server has CORS enabled for requests from the page you're opening the file from, otherwise the browser will block the request.

## Limitations

- **No persistence** — API key, base URL, model, and chat history are stored only in page memory (JavaScript variables), not `localStorage` or any backend. Refreshing the page clears everything.
- **No conversation history beyond the session** — there's no save/load or export feature.
- **Markdown renderer is minimal** — it's a small hand-written parser, not a full CommonMark implementation. It doesn't support nested lists, tables, or syntax-highlighted code blocks.
- **API key is sent from the browser** — this is a client-only app, so the key is visible in network requests made directly from your browser to the provider. Don't use this with untrusted/shared machines, and don't commit a key into the file.

## File Structure

```
chatbot.html   # everything — HTML, CSS, and JS in one file
```

## License

Use, modify, and share freely.
