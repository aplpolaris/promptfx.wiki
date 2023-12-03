The PromptKt library provides a number of features for working with LLM APIs, including:

- document chunking tools
- a local embedding (vector) database
- command-line chat tools
- support for AI pipelines (chaining prompts and/or APIs together)
- configurable prompt templates with [mustache](https://mustache.github.io/) support
- a basic tool chain execution service

Many of these features resemble features of [LangChain](https://python.langchain.com/).

# Command-Line Utilities

## `LocalEmbeddingIndex`

`LocalEmbeddingIndex` can be used to break up documents into chunks using a command-line script, with the following arguments:
```
  Arguments expected:
    <root folder> <options>
  Options:
    --reindex-all
    --reindex-new (default)
    --max-chunk-size=<size> (default 1000)
```

