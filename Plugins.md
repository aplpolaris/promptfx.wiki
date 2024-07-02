# PromptFx Plugin Development

## PromptKt Model Plugins

Model plugins are part of the `promptkt` package (or could potentially in the future be located in a separate package).

### Managing Model Implementations and API Support via `TextPlugin`

Models are provided via implementations of `TextPlugin` (TBD rename), which includes support for:

* model information (`Modelinfo` interface)
* embedding models (`EmbeddingService` interface)
* chat models (`TextChat` interface)
* text completion models (`TextCompletion` interface)
* vision language models (`VisionLanguageChat` interface)
* image generation models (`ImageGenerator` interface)
* (TBD) audio, moderation, and other models

Most model interfaces are defined in the `tri.ai.core` package. A current exception is `EmbeddingService`, which is defined in `tri.ai.embedding`. These are the core interfaces standardizing use of different kinds of models within `promptkt` and `promptfx`.

For use at runtime, these plugins are registered by

* adding a line to `META-INF.services/tri.ai.core.TextPlugin` (https://github.com/aplpolaris/promptfx/blob/main/promptkt/src/main/resources/META-INF/services/tri.ai.core.TextPlugin)
* adding a `provides` clause to `module-info.java` (https://github.com/aplpolaris/promptfx/blob/main/promptkt/src/main/kotlin/module-info.java), e.g.:
```java
    provides TextPlugin with OpenAiPlugin, GeminiAiPlugin;
```

At runtime, all registered plugins can be accessed via static methods within `TextPlugin` (see https://github.com/aplpolaris/promptfx/blob/main/promptkt/src/main/kotlin/tri/ai/core/TextPlugin.kt).

### Managing Model Information using `ModelIndex` Interface

Model listings can be managed within a `ModelIndex` object, which allows for the list of available models to be configured in three ways: (i) built-in resources, (ii) runtime YAML model file in either the runtime folder or `config/` folder, e.g. `openai-models.yaml`.

These files can be configured to include both model information and the list of "active" models within the UI. For example, the OpenAI model index includes the following built-in YAML:

```yaml
models: # model detail listing
audio: [ whisper-1 ]
chat: [ gpt-3.5-turbo, gpt-4o, gpt-4-turbo, gpt-4 ]
completion: [ gpt-3.5-turbo-instruct, davinci-002, babbage-002 ]
...
```

The runtime version of this file is:

```yaml
# Use lists below to override the OpenAI API models shown in PromptFx.
# Leave a list blank to use the defaults.
---
audio: [ ]
chat: [ gpt-3.5-turbo, gpt-4o, gpt-4-turbo, gpt-4, gpt-4-turbo-preview ]
completion: [ gpt-3.5-turbo-instruct, davinci-002, babbage-002 ]
embeddings: [ ]
moderation: [ ]
tts: [ ]
image_generator: [ ]
vision_language: [ ]
```

Note that blank lists leave the list of models in the UI unchanged, while providing a list with values changes what models are available in the UI.

### Model Plugin Implementations for Common GAI/LLM APIs

Currently, the following plugins are included in this repository:

* `OpenAiPlugin`, using registry of models from `OpenAiModelIndex` (`openai-models.yaml`)
* `GeminiPlugin`, using registry of models from `GeminiModelIndex` (`gemini-models.yaml`)

## PromptFx UI Plugins

### Managing UI Models and Appearance via `PromptFxPolicy`.

For use in the UI, there is an additional layer setting a *policy* via `PromptFxPolicy`, which makes it easier to switch between different configurations of models/plugins/APIs. The policy class allows configuration of:

* available embedding, text completion, chat, vision language, and image models
* default model settings for these
* available views/tabs across the UI (via `fun supportsView(simpleName: String)`)
* optional banner, usage buttons, and API key configuration buttons for the toolbar

Currently, the UI policy is hard-coded to the `PromptFxPolicyUnrestricted` implementation, which loads models from all available `TextPlugin`s. The policy is available for use within the UI via the global object `PromptFxModels`.

### Managing UI Views via `NavigableWorkspaceView`