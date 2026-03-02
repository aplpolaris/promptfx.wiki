`promptkt-core` contains core APIs for common generative AI functionality.

# Core APIs

Text/chat models include:
- `TextCompletion` - legacy completions API, with a simple text input and output (some legacy OpenAI models only)
- `TextChat` - legacy chat API, with a text conversation history and a single output (for models with text-only input and output)
- `MultimodalChat` - general chat with flexible multi-part conversations and multiple input/output types (for models with more general inputs and outputs)

Special types:
- `EmbeddingModel` - calculate embedding vector from one or more text strings, with optional dimensionality parameter
- `ImageGenerator` - generates an image from text, returning image URLs

Future:
- Moderation
- Audio (text-to-speech, speech-to-text)
- Responses

Deprecated:
- `VisionLanguageChat` - allowed messages with combined images and text, replaced by `MultimodalChat`

# Model Indices and Libraries

The 
