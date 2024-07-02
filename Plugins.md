# PromptFx Plugin Development

## Model Plugins

### `TextPlugin` Interface

Models are provided via implementations of `TextPlugin` (TBD rename), which includes support for:

* model information (`Modelinfo` interface)
* embedding models (`EmbeddingService` interface)
* chat models (`TextChat` interface)
* text completion models (`TextCompletion` interface)
* vision language models (`VisionLanguageChat` interface)
* image generation models (`ImageGenerator` interface)
* (TBD) audio, moderation, and other models

### `ModelIndex` Interface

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

### Model Plugin Implementations

Currently, the following plugins are included in this repository:

* `OpenAiPlugin`, using registry of models from `OpenAiModelIndex`
* `GeminiPlugin`, using registry of models from `GeminiModelIndex`


