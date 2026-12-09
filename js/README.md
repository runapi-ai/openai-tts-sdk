# OpenAI TTS JavaScript SDK for RunAPI

The OpenAI TTS JavaScript SDK is the language-specific package for OpenAI text-to-speech on RunAPI. Use this package to generate RunAPI-managed MP3 audio with TypeScript types and consistent RunAPI errors in JavaScript or TypeScript.

This README is the JavaScript package guide inside the public `openai-tts-sdk` repository. For the repository overview, start at `../README.md`; for model details, use https://runapi.ai/models/openai-tts; for API reference, use https://runapi.ai/docs/api/openai-tts/text-to-speech; for SDK docs, use https://runapi.ai/docs/resources/sdks.

## Install

```bash
npm install @runapi.ai/openai-tts
```

## Quick start

```typescript
import { OpenaiTtsClient } from '@runapi.ai/openai-tts';

const client = new OpenaiTtsClient(); // reads RUNAPI_API_KEY
const result = await client.textToSpeech.run({
  model: 'tts-1',
  text: 'Hello from RunAPI.',
});
console.log(result.audios[0].url);
```

RunAPI-generated file URLs are temporary. Download and store generated audio in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Language notes

Use the TypeScript types in `src/types.ts` and the `textToSpeech` resource when building audio applications. Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys.

## Links

- Model page: https://runapi.ai/models/openai-tts
- SDK docs: https://runapi.ai/docs/resources/sdks
- Product docs: https://runapi.ai/docs/api/openai-tts/text-to-speech
- Pricing and rate limits: https://runapi.ai/models/openai-tts/tts-1
- Full catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/openai-tts-sdk

## License

Licensed under the Apache License, Version 2.0.
