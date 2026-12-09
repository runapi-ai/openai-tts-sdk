# OpenAI TTS Ruby SDK for RunAPI

The OpenAI TTS Ruby SDK is the language-specific package for OpenAI text-to-speech on RunAPI. Use this package to generate RunAPI-managed MP3 audio with keyword arguments and consistent RunAPI errors in Ruby.

This README is the Ruby package guide inside the public `openai-tts-sdk` repository. For the repository overview, start at `../README.md`; for model details, use https://runapi.ai/models/openai-tts; for API reference, use https://runapi.ai/docs/api/openai-tts/text-to-speech; for SDK docs, use https://runapi.ai/docs/resources/sdks.

## Install

```bash
gem install runapi-openai-tts
```

## Quick start

```ruby
require "runapi/openai_tts"

client = RunApi::OpenaiTts::Client.new # reads RUNAPI_API_KEY
result = client.text_to_speech.run(
  model: "tts-1",
  text: "Hello from RunAPI."
)
puts result.audios.first.url
```

RunAPI-generated file URLs are temporary. Download and store generated audio in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Language notes

Use Ruby keyword arguments and the `RunApi::Core` error classes when building speech jobs, Rails workers, or scripts. The available resource is `text_to_speech`. Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys.

## Links

- Model page: https://runapi.ai/models/openai-tts
- SDK docs: https://runapi.ai/docs/resources/sdks
- Product docs: https://runapi.ai/docs/api/openai-tts/text-to-speech
- Pricing and rate limits: https://runapi.ai/models/openai-tts/tts-1
- Full catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/openai-tts-sdk

## License

Licensed under the Apache License, Version 2.0.
