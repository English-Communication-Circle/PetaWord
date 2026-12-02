# PetaWord

A Discord bot for learning English vocabulary through clear explanations and educational illustrations. Send it an English or Japanese word or phrase, and it replies with an English explanation and, when image generation succeeds, an illustration.

## What it does

- Explains a word or phrase in English, including its meaning, nuance or usage, and an example sentence.
- Accepts both English and Japanese input. Japanese input is explained in English.
- Generates a simple educational illustration without text labels.
- Supports a few utility commands: `!ping`, `!hello`, and `!info`.

## How it works

1. The bot ignores messages from other bots and empty messages.
2. Messages starting with `!` are treated as commands. Other messages are handled as vocabulary to explain.
3. Gemini generates the English explanation, including meaning, nuance or usage, and an example sentence.
4. The bot sends the explanation as soon as it is ready, without waiting for image generation.
5. In parallel, the bot prepares an illustration with ElevenLabs. If the input contains Japanese, Gemini first translates it into English for the image prompt. The illustration is sent as a separate message when ready; if image generation fails, the bot sends an error notice. If explanation generation fails, the bot reports an error instead.

The current code uses Gemini's `gemini-3.5-flash-lite` model for text and the `gemini-3.1-flash-lite-image` model through ElevenLabs for images.

## Requirements

- Node.js with built-in `fetch` support
- A Discord application and bot token
- A Gemini API key
- An ElevenLabs API key with access to image generation

The ElevenLabs Image & Video API may require a Pro plan or higher and Image & Video or Flows permission. Model availability, plan requirements, usage limits, and credits may vary.

## Setup

1. Clone this repository and install its dependencies:

   ```powershell
   npm install
   ```

2. In the [Discord Developer Portal](https://discord.com/developers/applications), create an application and add a bot. Enable **Message Content Intent** on the bot's settings page.

3. Invite the bot to your server with permission to view channels, send messages, attach files, and embed links.

4. Create a `.env` file in the project root and add your credentials:

   ```dotenv
   DISCORD_TOKEN=your-discord-bot-token
   GEMINI_API_KEY=your-gemini-api-key
   ELEVENLABS_API_KEY=your-elevenlabs-api-key
   ```

5. Start the bot:

   ```powershell
   node index.js
   ```

The `.env` file is excluded from Git. Keep your tokens and API keys private, and never commit them.

## Commands

| Command | Description |
| --- | --- |
| `!ping` | Replies with the bot's message latency. |
| `!hello` | Greets the user. |
| `!info` | Shows basic bot information, server count, and WebSocket latency. |

Commands use the `!` prefix. Other non-empty messages are treated as vocabulary input, so consider using a dedicated channel for the bot.

## Data sent to external services

Messages used for vocabulary explanations are sent to Gemini. For illustration generation, English input is sent to ElevenLabs; Japanese input is first sent to Gemini for translation, then the English result is sent to ElevenLabs. Avoid sending sensitive information to the bot.
