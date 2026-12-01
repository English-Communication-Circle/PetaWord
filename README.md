# English Word Explainer Bot

- This is a Discord bot that explains the meanings of English words. It uses the Gemini API to generate explanations for words provided by users.

- if you input English words, the bot will respond with a detailed explanation of the word's meaning, usage, and examples.

- if you input Japanese words, the bot will respond with a detailed explanation of the word's meaning, usage, and examples in English.

- For Japanese input, Gemini translates the vocabulary to English before ElevenLabs generates the related image.

- Gemini API generates the English explanation, and ElevenLabs generates an educational illustration for each word or phrase.

## Setup

Set the `GEMINI_API_KEY` environment variable for Gemini text generation, `ELEVENLABS_API_KEY` for ElevenLabs image generation, and `DISCORD_TOKEN` for your Discord bot.

For example, in PowerShell:

```powershell
$env:GEMINI_API_KEY = "your-gemini-api-key"
$env:ELEVENLABS_API_KEY = "your-elevenlabs-api-key"
$env:DISCORD_TOKEN = "your-discord-bot-token"
node index.js
```

The ElevenLabs Image & Video API requires a Pro plan or above and an API key with Image & Video or Flows permission. Image generation is subject to model availability, usage limits, and credits.