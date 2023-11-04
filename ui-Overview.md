# Purpose

PromptFx is designed to help you (i) rapidly create and test prompts and other generative AI tools, and (ii) use generative AI for basic local applications such as PDF document Q&A, translation, and more.

# Organization

The PromptFx User Interface is divided into:

- A navigation bar at the top, allowing you to move forward/backward between different views, enter a "full screen" mode, and manage the default models used for text completion and embeddings.
- A navigation bar at the left, where you can navigate to different views.
- A main view, which is generally divided into inputs and outputs.
- A parameters panel at the right, where you can adjust model settings, prompt settings, etc. for the view.
- A "Run" button and status bar, for executing tasks using remote APIs.

# Views

PromptFx has views for testing AI/ML models and for a number of basic applications. These views are organized into tabs on the left side of the UI:

- The [OpenAI API] tab contains views for testing OpenAI API functionality, as documented at https://platform.openai.com/docs/api-reference.
- The [Tools] tab contains views for testing prompts.
- The [Documents] tab contains views for working with documents, including document Q&A and other tasks.
- The [Text] tab contains views for natural language processing (NLP) and basic text processing (e.g. summarization, translation, sentiment analysis, etc.)
- The [Fun] tab (beta) contains views that may be less useful, but still fun! (like converting text to emoji, or having the AI chat with itself)
- The [Audio] tab (beta) contains a view for speech-to-text (using OpenAI's Whisper model)
- The [Vision] tab (beta) contains a view for speech-to-image (using OpenAI's DALL-E mdoel)
- The [Integrations] tab (beta) contains sample views that combine NLP tasks with API calls.