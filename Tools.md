# Prompt Library View

The `Prompt Library` view shows built-in and custom prompts.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/5e1b45a5-5f6e-442f-a9b9-efb88a30d184)

You can view a prompt by selecting it at left, or open the runtime configurable prompts in the system editor using the edit button. The `Send to Template View` will open the selected prompt in the template view (as described below) so it can be tested.

# Prompt Scripting View

The `Prompt Scripting` view is for batch executing a template prompt with a series of inputs.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/48facd7d-7019-4013-92ce-bd805e3e7af1)

* Under `Filter`, you may optionally set either a regex filter or an LLM filter. If the latter, the filter should contain the template field ``{{input}}`` and should be designed to include the word "yes" in the response if an item should be included in the processing.
* Under `Template`, select or provide a template with the single field ``{{input}}`` to use for all prompts.
* Under `Inputs`, provide a series of text inputs to batch process. By default, these are assumed to be line separated, but you can set alternate separators under `Scripting Options` (e.g. `\n\n` if each chunk is separated by an empty line).

Depending on input, batch processing can consume a lot of tokens, so the default limit on number to process is set to 10. This can be adjusted under `Scripting Options`.

The output pane is designed to show any of the following, depending on selection under `Scripting Options`:
* Unique Results
* All Results
* Results as CSV (joining the output on the same line as the input).

# Prompt Template View

The `Prompt Template` view is for experimenting with prompts. Enter the template at top, using [mustache](https://mustache.github.io/) syntax, and it will provide a list of inputs. This can be used, e.g. to quickly try different models, tweak the prompt template, etc.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/3a1d64b7-ecb8-49df-933b-458776351c36)

# Prompt Validator View

The `Prompt Validator` view is for testing an initial prompt using a secondary evaluation prompt. This needs more development, but could be useful for trying out a series of two prompts, e.g. generate some JSON and then check that the JSON is valid.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/d815882f-47d0-49ce-ad81-c30c69bdb26d)