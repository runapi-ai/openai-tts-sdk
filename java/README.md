# OpenAI TTS Java SDK for RunAPI

[![Maven Central](https://img.shields.io/maven-central/v/ai.runapi/runapi-openai-tts)](https://central.sonatype.com/artifact/ai.runapi/runapi-openai-tts)

The OpenAI TTS Java SDK is the language-specific package for OpenAI text-to-speech on RunAPI. Use it when your Java application needs typed builders, RunAPI-managed MP3 responses, and consistent RunAPI errors.

This README is the Java package guide inside the public `openai-tts-sdk` repository. For the repository overview, start at `../README.md`; for model details, use https://runapi.ai/models/openai-tts; for API reference, use https://runapi.ai/docs/api/openai-tts/text-to-speech; for SDK docs, use https://runapi.ai/docs/resources/sdks.

## Requirements

The Java SDK targets Java 8 bytecode and is tested on Java 8, 11, 17, and 21.

## Install

Gradle:

```kotlin
dependencies {
  implementation("ai.runapi:runapi-openai-tts:0.2.0")
}
```

Maven:

```xml
<dependency>
  <groupId>ai.runapi</groupId>
  <artifactId>runapi-openai-tts</artifactId>
  <version>0.2.0</version>
</dependency>
```

Use the BOM when multiple RunAPI Java modules are installed:

```kotlin
dependencies {
  implementation(platform("ai.runapi:runapi-bom:0.12.2"))
  implementation("ai.runapi:runapi-openai-tts")
}
```

## Quick start

```java
import ai.runapi.openaitts.OpenaiTtsClient;
import ai.runapi.openaitts.types.TextToSpeechModel;
import ai.runapi.openaitts.types.TextToSpeechParams;
import ai.runapi.openaitts.types.TextToSpeechResponse;

try (OpenaiTtsClient client = OpenaiTtsClient.builder()
    .apiKey(System.getenv("RUNAPI_API_KEY"))
    .build()) {
  TextToSpeechResponse result = client.textToSpeech().run(
      TextToSpeechParams.builder()
          .model(TextToSpeechModel.TTS_1)
          .text("Hello from RunAPI.")
          .build()
  );

  String audioUrl = result.getAudios().get(0).getUrl();
}
```

RunAPI-generated file URLs are temporary. Download and store generated audio in your own durable storage within 7 days; do not treat returned URLs as long-term assets.

## Links

- Model page: https://runapi.ai/models/openai-tts
- SDK docs: https://runapi.ai/docs/resources/sdks
- Product docs: https://runapi.ai/docs/api/openai-tts/text-to-speech
- Pricing and rate limits: https://runapi.ai/models/openai-tts/tts-1
- Full catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/openai-tts-sdk

## License

Licensed under the Apache License, Version 2.0.
