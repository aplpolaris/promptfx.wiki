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

+++ Sample PowerShell Script for Generating a Set of Answers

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
	Write-Host $command
    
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