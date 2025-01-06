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