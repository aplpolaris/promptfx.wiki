# Using PromptFx with Ollama

With versions 0.11.0 and later, you can configure OpenAI compatible API endpoints at runtime, allowing PromptFx to be used with [Ollama](https://ollama.com/) and other APIs.

These APIs are configured in `openai-api-config.yaml`, which should be placed in the `config\` directory. Here is a sample configuration:
```yaml
# Library of OpenAI API compatible endpoints
---
endpoints:
  - source: OpenAI (pluggable config)
    settings:
      baseUrl: https://api.openai.com/v1/
      apiKeyFile: apikey.txt
      apiKeyRegistry: OPENAI_API_KEY
      logLevel: None
      timeoutSeconds: 60
    modelFileName: openai-models.yaml
```

