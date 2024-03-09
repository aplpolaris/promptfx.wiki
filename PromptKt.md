The PromptKt library provides a number of features for working with LLM APIs, including:

- document chunking tools
- a local embedding (vector) database
- command-line chat tools
- support for AI pipelines (chaining prompts and/or APIs together)
- configurable prompt templates with [mustache](https://mustache.github.io/) support
- a basic [tool chain execution service](https://github.com/aplpolaris/promptfx/wiki/PromptKt-Task-Pipeline)

Many of these features resemble features of [LangChain](https://python.langchain.com/).

# Command-Line Utilities

## `LocalDocumentManager`

`tri.ai.text.chunks.LocalDocumentManager` manages document processing without embeddings, using a command-line script, with the following arguments:
```
Arguments expected:
  <root folder> <options>
Options:
  --reindex-all
  --reindex-new (default)
  --max-chunk-size=<size> (default 1000)
  --index-file=<file> (default docs.json)
```

The document chunker supports extensions `.pdf`, `.docx`, `.doc`, and `.txt`, and will preprocess documents, extracting plaintext, before breaking them up into chunks. The chunk information is saved in the target file, with the following schema. Note that the id provides an absolute path to the plaintext file, while the sections indicate the first and last characters of the chunk within this file.
```json
{
  "documents" : [ {
    "metadata" : {
      "id" : "(absolute path to file.txt)"
    },
    "sections" : [ {
      "first" : 0,
      "last" : 2670
    } ]
  } ]
}
```

In the future, we plan to add parameters to specify:
- option to include chunk text in JSON output
- alternate chunking strategies
- hierarchical and/or multiple simultaneous chunking strategies
- automatic embedding calculations

## `LocalEmbeddingIndex`

`tri.ai.embedding.LocalEmbeddingIndex` is similar to `LocalDocumentManager`, but also calculates embedding vectors for chunks. It executes using a command-line script with the following arguments:
```
  Arguments expected:
    <root folder> <options>
  Options:
    --reindex-all
    --reindex-new (default)
    --max-chunk-size=<size> (default 1000)
```

The document chunker supports extensions `.pdf`, `.docx`, `.doc`, and `.txt`, and will preprocess documents, extracting plaintext, before breaking them up into chunks. It then calculates embedding vectors for each chunk, saving the chunk information and associated vectors to `embeddings.json` with the following schema:
```json
{
  "(absolute path to file.txt)" : {
    "path" : "(absolute path to file.txt)",
    "sections" : [ {
      "embedding" : [ 0.1, 0.2, 0.3 ],
      "start" : 0,
      "end" : 919
    } ]
  }
}
```

Currently, this uses OpenAI's API embedding model. In the future, we plan to add parameters to specify:
- other embedding models
- alternate embedding files
- lower precision vectors

## `AiPromptRunner`

`tri.ai.prompt.run.AiPromptRunner` is designed to execute a batch series of prompts and compile the results in an output file. It executes using a command-line script with the following arguments:
```
  Arguments expected:
    <input file> <output file> <options>
  Options:
    --database
```

Input/output files should be either `.json`, `.yaml`, or `.yml` files. Input files correspond to the object defined in `tri.ai.prompt.run.AiPromptBatchCyclic.kt`. Here is a sample input file:

```yaml
{
  "model" : "gpt-3.5-turbo",
  "prompt" : [ "Give me a friendly saying in {{language}}." ],
  "promptParams" : {
  "language" : [ "French", "German", "Japanese", "Spanish" ]
  },
  "runs" : 12
}
```

The output file will include a unique trace for each prompt execution. The trace includes information about the prompt, the model, the result, and execution details. If the `database` flag is set, these will be divided into different tables, resulting in a much smaller file size. Otherwise, the result will be a list of prompt trace objects, with potentially a lot of duplicated information (such as model configuration).

# Command-Line Chat (Experimental)

## `OpenAiSimpleChat`

`tri.ai.openai.apps.OpenAiSimpleChat` is a simple example of command-line chat with GPT 3.5 and a history limit of 10 messages. It cannot currently be configured, but could easily be copied and customized.

## `OpenAiMemoryChat`

`tri.ai.openai.apps.OpenAiMemoryChat` is an experimental chat with GPT 3.5 where chat history is saved along with embedding vectors and periodic conversation summaries. These embeddings are used to find relevant topics within a long-running conversation, allowing the model to speak to parts of the conversation that happened much earlier, or even within a different session. The conversation, including user input, responses, and conversation summaries, is saved to `memory.json`.