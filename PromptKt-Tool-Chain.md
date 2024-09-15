`PromptKt` supports "planning and execution" chains through tool selection and use in the package `tri.ai.tools`.

# Basic Example

## Example Tool Use

```kotlin
    @Test
    fun testTools() {
        OpenAiClient.INSTANCE.settings.logLevel = LogLevel.None

        val tool1 = object : Tool("Calculator", "Use this to do math") {
            override suspend fun run(input: String) = "42"
        }
        val tool2 = object : Tool("Romanizer", "Converts numbers to Roman numerals") {
            override suspend fun run(input: String) = input.toInt().let {
                when (it) {
                    42 -> "XLII"
                    84 -> "LXXXIV"
                    else -> "I don't know"
                }
            }
        }

        ToolChainExecutor(OpenAiCompletionChat())
            .executeChain("Multiply 21 times 2 and then convert it to Roman numerals.", listOf(tool1, tool2))
    }
```