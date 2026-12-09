# OpenAI TTS Go SDK for RunAPI

The OpenAI TTS Go SDK is the language-specific package for OpenAI text-to-speech on RunAPI. Use this package to generate RunAPI-managed MP3 audio with typed request parameters and consistent RunAPI errors in Go.

This README is the Go package guide inside the public `openai-tts-sdk` repository. For the repository overview, start at `../README.md`; for model details, use https://runapi.ai/models/openai-tts; for API reference, use https://runapi.ai/docs/api/openai-tts/text-to-speech; for SDK docs, use https://runapi.ai/docs/resources/sdks.

## Install

```bash
go get github.com/runapi-ai/openai-tts-sdk/go@latest
```

## Quick start

```go
import (
  "context"
  "fmt"
  "log"

  "github.com/runapi-ai/openai-tts-sdk/go/openaitts"
)

client, err := openaitts.NewClient() // reads RUNAPI_API_KEY
if err != nil {
  log.Fatal(err)
}

result, err := client.TextToSpeech.Run(context.Background(), openaitts.TextToSpeechParams{
  Model: "tts-1",
  Text:  "Hello from RunAPI.",
})
if err != nil {
  log.Fatal(err)
}
fmt.Println(result.Audios[0].URL)
```

RunAPI-generated file URLs are temporary. Download and store generated audio in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Language notes

Use the public Go module with `github.com/runapi-ai/core-sdk/go` options when building speech services, CLIs, or workers. The available resource is `TextToSpeech`. Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys.

## Links

- Model page: https://runapi.ai/models/openai-tts
- SDK docs: https://runapi.ai/docs/resources/sdks
- Product docs: https://runapi.ai/docs/api/openai-tts/text-to-speech
- Pricing and rate limits: https://runapi.ai/models/openai-tts/tts-1
- Full catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/openai-tts-sdk

## License

Licensed under the Apache License, Version 2.0.
