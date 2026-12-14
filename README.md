# AI Universe v2.0

A dark, responsive multi-AI chat app with a Node.js backend. It supports ChatGPT (OpenAI), Gemini (Google), and Claude (Anthropic), including a sequential group-chat mode where each selected AI receives the conversation plus earlier replies.

## Requirements
- Node.js 20+
- API keys for the providers you want to use. Each provider bills separately under its own account; ChatGPT subscriptions do not include API usage credits.

## Run locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Add the API keys you have to `.env`.
6. Run `npm start`.
7. Open `http://localhost:3000`.

You can run with only one provider key; other providers show as not connected.

## Security
- Keep `.env` private. Never put provider keys in `public/`, commit them to Git, or paste them into a public chat.
- Use HTTPS and add authentication, rate limits, and persistent storage before public deployment.
- This starter does not include user accounts, database persistence, streaming, payments, or production abuse controls.
- The browser currently keeps conversation context in page memory only.

## Group chat behavior
The selected providers are called one after another. Each later provider sees the user's message and earlier AI replies. This is a simple sequential discussion, not a live autonomous loop.

## Siri
Siri is not included as a direct provider: Apple does not offer a general public Siri chatbot API equivalent to these providers. A separate Apple Shortcuts/device integration would need to be designed.

## Provider references
- OpenAI Responses API: https://developers.openai.com/api/docs/quickstart
- Gemini API: https://ai.google.dev/gemini-api/docs/get-started
- Claude Messages API: https://platform.claude.com/docs/en/api/overview
