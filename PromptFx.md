# PromptFx Runtime Capabilities and Scripts

## Configuring Views at Runtime

PromptFx views can be configured entirely at runtime, if they are limited to a single prompt with text input and output. To do this, modify the files `views.yaml`, `prompts.yaml`, and `modes.yaml` in the runtime `config\` folder. (Versions of these yaml files are also included in the codebase, but the runtime versions will add to and/or replace the default configurations.)

For example, let's say we want to build a view around a prompt for extracting dates. Add the following to `prompts.yaml`:
```yaml
date-extraction: |
  Extract a list of dates from the following text, and format as {{DATE_FORMAT}}.
  '''
  {{{input}}}
  '''
```

Here is how to add a simple view to extract a list of dates from input text. Add the following to `views.yaml`. Note that the `id` under `promptConfig` should match the key used in the prompts file.
```yaml
date-extraction:
  category: Text
  title: Date Extraction
  description: Extract all dates from input text and provide as a list.
  modeOptions:
    - id: date-formats
      templateId: DATE_FORMAT
      label: Date Format
  promptConfig:
    id: date-extraction
  isShowModelParameters: false
  isShowMultipleResponseOption: false
```
For each option listed under `modeOptions`, add a corresponding entry to `modes.yaml` to provide the list of options for users to pick from for dates (they will also be able to edit the option in the UI at runtime). Here the value can be a list, or a map of key-value pairs (second example below). The key must match the `id` under `modeOptions`.
```yaml
date-formats:
  - ISO8601 Date
  - MMM dd, yyyy
  - yyyy/MM/dd
  - the 12th of February

date-formats-as-map:
  "ISO8601": ISO8601 Date
  "Standard": MMM dd, yyyy
  "Year First": yyyy/MM/dd
  "Long form": the 12th of February
```

Running PromptFx with this configuration, the following view is added under the `Text` tab:

![image](https://github.com/user-attachments/assets/338c6cc3-be10-4fa5-a688-9c012f82970e)

## `DocumentQaScript`

NOTE: CLI utilities are undergoing significant change with versions 0.10.0+. The document Q&A scripting will be moved to [PromptKt](https://github.com/aplpolaris/promptfx/wiki/PromptKt#command-line-utilities).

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

### Sample PowerShell Script for Generating a Set of Answers

Here is a sample PowerShell script that can be used to generate answers for a set of questions. This would require an API key file in the same directory, and look for a different question in each line of `questions.txt`, generating results saved in `output.txt`.
```ps1
# Print the current Java version
$javaVersion = java -version 2>&1
Write-Host "Current Java Version:"
Write-Host $javaVersion

# Define the path to the folder containing your research papers
$folderPath = "my-research-papers"

# Define the path to your jar file
$jarFilePath = "...\promptfx\target\promptfx-0.9.1-SNAPSHOT-jar-with-dependencies.jar"

# Define the file containing the list of questions
$questionsFile = "questions.txt"

# Define the output file to store the results
$outputFile = "outputs.txt"

# Clear the output file if it exists to start fresh
Clear-Content $outputFile

# Read the list of questions from the file
$questions = Get-Content $questionsFile

# Loop through each question
foreach ($question in $questions) {
    # Construct the command
    $command = "java -cp $jarFilePath tri.promptfx.docs.DocumentQaScript --folder=$folderPath --question=```\```"$question```\```""
    Write-Host $question
    
    # Execute the command and capture the output
    $output = Invoke-Expression $command
    
    # Append the question and the corresponding output to the output file
    Add-Content $outputFile "`nQuestion: $question"
    Add-Content $outputFile "Answer: $output"
    Add-Content $outputFile "`n---`n"
}

Write-Host "Processing complete. Results saved in $outputFile."

# Pause to allow the user to view the output before closing
Read-Host -Prompt "Press Enter to exit"
```