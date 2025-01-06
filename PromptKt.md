The PromptKt library provides a number of features for working with LLM APIs, including:

- document chunking tools
- a local embedding (vector) database
- command-line chat tools
- support for [AI pipelines](https://github.com/aplpolaris/promptfx/wiki/PromptKt-Task-Pipeline) (chaining prompts and/or APIs together)
- configurable prompt templates with [mustache](https://mustache.github.io/) support
- a basic [tool chain execution service](https://github.com/aplpolaris/promptfx/wiki/PromptKt-Tool-Chain)

Many of these features resemble features of [LangChain](https://python.langchain.com/).

# Command-Line Utilities

## `DocumentQaScript`

`tri.promptfx.docs.DocumentQaScript` (in the PromptFx package) allows asking command-line questions of document sets:
```
Required arguments:
  --folder=<folder>
  --question=<question>
Optional arguments:
  --completion-model=<modelId> (optional)
  --embedding-model=<modelId> (optional)
```

Example: `java -jar promptfx-xxx.jar tri.promptfx.docs.DocumentQaScript --folder=my-research-papers --question=\"What are trace diagrams\"`

The folder is resolved as it is in the PromptFx UI, where it is managed as an application preference. (In other words, the last directory used in PromptFx will be used as the parent directory for questions.) If not specified, the completion model and embedding model will default to the default setting in the PromptFx UI.

## `DocumentChunker`

`tri.ai.cli.DocumentChunker` manages document processing without embeddings, using a command-line script, with the following arguments:
```
Arguments expected:
  <root folder> <options>
Options:
  --reindex-all
  --reindex-new (default)
  --max-chunk-size=<size> (default 1000)
  --index-file=<file> (default docs.json)
```

The document chunker supports extensions `.pdf`, `.docx`, `.doc`, and `.txt`, and will preprocess documents, extracting plaintext, before breaking them up into chunks. The chunk information is saved in the target file, with the following schema:

```json
{
  "version" : "1.0",
  "metadata" : { },
  "docs" : [ {
    "metadata" : {
      "id" : "file.txt",
      "title" : "file",
      "date" : [ 2024, 4, 2 ],
      "path" : "file:/D:/path-to-file/file.txt",
      "relativePath" : "file.txt"
    },
    "chunks" : [ {
      "first" : 0,
      "last" : 2670
    } ]
  } ]
}
```
This file can be loaded into the `Text Manager` view as described in [[Tools]].

In the future, we plan to add parameters to specify:
- option to include chunk text in JSON output
- alternate chunking strategies
- hierarchical and/or multiple simultaneous chunking strategies
- automatic embedding calculations

## `DocumentEmbeddings`

`tri.ai.cli.DocumentEmbeddings` is similar to `DocumentChunker`, but also calculates embedding vectors for chunks. It executes using a command-line script with the following arguments:
```
  Arguments expected:
    <root folder> <options>
  Options:
    --reindex-all
    --reindex-new (default)
    --max-chunk-size=<size> (default 1000)
```
The document chunker works as described above. This runnable also calculates embedding vectors using the default embedding model, saving the result to `embeddings2.json` in the same folder. Embeddings are associated with chunk metadata as shown here:
```json
    "chunks" : [ {
      "first" : 0,
      "last" : 919,
      "attributes" : {
        "embeddings" : {
          "text-embedding-ada-002" : [ 0.0, 0.1 ]
        }
      }
    } ]
```
This file overwrites the default file in [[Documents]] views, and can be loaded into the `Text Manager` view as described in [[Tools]].

Currently, this uses OpenAI's API embedding model. In the future, we plan to add parameters to specify:
- other embedding models
- alternate embedding files
- lower precision vectors

## `PromptBatchRunner`

`tri.ai.cli.PromptBatchRunner` is designed to execute a batch series of prompts and compile the results in an output file. It executes using a command-line script with the following arguments:
```
  Arguments expected:
    <input file> <output file> <options>
  Options:
    --database
```

Input/output files should be either `.json`, `.yaml`, or `.yml` files. Input files correspond to the object defined in `tri.ai.prompt.trace.batch.AiPromptBatchCyclic.kt`. Here is a sample input file:

```json
{
  "id" : "test",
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

`tri.ai.cli.OpenAiSimpleChat` is a simple example of command-line chat with GPT 3.5 and a history limit of 10 messages. It cannot currently be configured, but could easily be copied and customized.

## `OpenAiMemoryChat`

`tri.ai.cli.OpenAiMemoryChat` is an experimental chat with GPT 3.5 where chat history is saved along with embedding vectors and periodic conversation summaries. These embeddings are used to find relevant topics within a long-running conversation, allowing the model to speak to parts of the conversation that happened much earlier, or even within a different session. The conversation, including user input, responses, and conversation summaries, is saved to `memory.json`.