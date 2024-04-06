# Prompt Library View

The `Prompt Library` view shows built-in and custom prompts.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/5e1b45a5-5f6e-442f-a9b9-efb88a30d184)

You can view a prompt by selecting it at left, or open the runtime configurable prompts in the system editor using the edit button. The `Send to Template View` will open the selected prompt in the template view (as described below) so it can be tested.

# Prompt Scripting View

The `Prompt Scripting` view is for batch executing a template prompt with a series of inputs.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/c33020e4-3ab7-4e06-9904-7a8c0080899d)

## Configuring Script Inputs

Under `Prompt Settings`:

* select or provide a prompt template with a single field ``{{input}}`` to use for processing all inputs.

Under `Select Inputs`:

* Use `Inputs` to provide a series of text inputs to batch process. By default, these are assumed to be line separated, but you can set alternate separators under `Data Import` on the parameters pane (e.g. `\n\n` if each chunk is separated by an empty line).
* There is an option to skip the first line of input (e.g. when processing CSV files) on the parameters pane.
* Alternately, click the file icon to load content from a file into the text pane
* You can also use the import icon to load content from a text library JSON file. These files can be generated on the text library view (see below) or in the document views (see [[Documents]]).
* Use `Filter` to optionally set either a regex filter or an LLM filter. If the latter, the filter should contain the template field ``{{input}}`` and should be designed to include the word "yes" in the response if an item should be included in the processing.

Depending on input, batch processing can consume a lot of tokens, so the default limit on number to process is set to 10. This can be adjusted under `Batch Processing` options on the parameters pane.

## Configuring Script Outputs

The output pane shows a list of results, as well as a text area summarizing the outputs.

* Use the context menu in the list to see prompt details, or to `Try in template view` (or click the paper airplane).
* You can export the entire list of results as a prompt trace file using the download button.
* The text area may be populated with multiple text summaries based on selection under `Output Options` on the parameters pane.
  * `Unique Results` shows a list of unique results with counts of occurence
  * `All Results` shows a list of all results
  * `As CSV` shows results as a CSV column appended to input lines
  * `LLM Summary` creates a summarization of all results using prompts specified under `Result Summarization Template` on the parameters pane.

# Prompt Template View

The `Prompt Template` view is for experimenting with prompts. Enter the template at top, using [mustache](https://mustache.github.io/) syntax, and it will provide a list of inputs. This can be used, e.g. to quickly try different models, tweak the prompt template, etc.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/3a1d64b7-ecb8-49df-933b-458776351c36)

# Prompt Validator View

The `Prompt Validator` view is for testing an initial prompt using a secondary evaluation prompt. This needs more development, but could be useful for trying out a series of two prompts, e.g. generate some JSON and then check that the JSON is valid.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/d815882f-47d0-49ce-ad81-c30c69bdb26d)

# Text Manager View

The `Text Manager` view is for managing collections of documents/text.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/3febee10-159d-4112-b013-a9fd2703a388)

PromptFx manages text collections as a "library", consisting of a set of "documents", each of which contains a set of "chunks" or "snippets". These libraries are created automatically in the document views (see [[Documents]]), and also can be created manually in this view.

## Creating Text Libraries

Click `Create...` to open a wizard for generating a text library.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/b74c0578-d2a6-438c-b1bc-25e09997d1c6)

The first tab `Select Source` has four modes:

* **File** mode, for generating a library with a single document from that file. This will scrape text from some formats (`pdf,doc,docx`) while other formats will be read as-is.
* **Folder** mode, for generating a library from all documents in a single folder.
* **User Input** mode, for generating a library with a single document based on user input in a text area.
* **Web Scraping** mode, for generating a library by scraping a website.

Click `Next` to proceed to the next tab `Configure Chunking`. The application may pause for a second while loading in the first document specified in the previous tab.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/84007b40-ce13-4b65-836d-58f700144b1d)

This tab has four modes:

* **Automatic** mode, for generating chunks automatically from text, using the same algorithm used in [[Documents]].
* **Delimiter** mode, for breaking up chunks by white space or other delimiters.
* **Regex** mode, for breaking up chunks by regex.
* **Field** mode is a planned future feature.

Click `Finish` to load the resulting chunks into the view. The new library will show up under `Document Collections` and be selected. Be sure to use `Save...` if you want to be able to reload the library later.

## Working with Text Libraries

The list view under `Document Collections` shows all currently loaded document collections. Select a collection to see documents in the second list view, and select one or more documents to see all associated chunks in the third list view. Information about selected library, document(s), and chunk(s) will be displayed on the right side of the view.

Libraries are not saved automatically, and changes are not tracked. Use `Save...` to save the library information as a JSON file, and `Load...` to restore it later. However, any libraries in the view that have been saved to a file will be automatically loaded the next time you start `PromptFx`. (This may cause a short delay when you first open the `Text Manager` tab.)

Additional notes:

* You can remove libraries from the view using the context menu (`Remove Selected Library`)
* You can remove documents from a library using the context menu (`Remove Selected Document(s)`)
* You can remove chunks from selected documents using the context menu (`Remove Selected Chunks(s)`)

## Working with Embeddings

Document libraries are designed so embeddings can be saved by chunk.

* Use `Calculate Embeddings` to generate embeddings for the current embedding model for all chunks in the given library. This may take some time and consume a lot of tokens, so use this with caution.
* Once calculated, save the library to file again to ensure the embedding vectors are available for future use.
* You can search through documents semantically using the filter button in the text chunk view. Enter a query, and the third view will update to show the top matching snippets, along with a score for each.

![image](https://github.com/aplpolaris/promptfx/assets/13057929/91d65fcb-64b2-4f30-9414-c9385e2c9359)

