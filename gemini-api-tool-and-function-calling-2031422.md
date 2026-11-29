# Gemini API: Tool and Function Calling
This is the repository for the LinkedIn Learning course `Gemini API: Tool and Function Calling`. The full course is available from [LinkedIn Learning][lil-course-url].

![lil-thumbnail-url]

## Course Description

Leverage the function calling feature in Gemini API to build integrations between AI models and their environments—turning simple chatbots into powerful agentic assistants. Instructor Fikayo Adepoju begins by discussing what function calling is all about: the benefits, use cases, and its relationship and semblance with tool calling. He then dives deep into the art of defining functions for models to suggest and generate arguments for, and then explores different modes that give you more control over how the function calling operation goes. From there, he shows how to define, generate, and invoke functions. Fikayo wraps up by covering how to use grounding with Google Search to ensure accurate responses, as well as best practices for implementing function calling. Tune in and start taking advantage of function calling in your Gemini API applications.

## Repository Contents

This repository contains the Python examples used in the course. The scripts are organized by topic and can be run individually:

| Directory | Topics and examples |
| --- | --- |
| `01-understanding-fc/` | Basic Gemini API setup, a first function call, and a setup smoke check |
| `02-declaring-functions/` | Function declarations and function-calling modes |
| `03-calling-functions/` | Single-turn, multi-turn, automatic, parallel, and compositional function calling |
| `04-tool-use/` | Gemini tools for code execution, Google Search grounding, and URL context |

Several examples use mock data to demonstrate tool and function interactions without connecting to a real application backend. The user lookup example also makes HTTP requests to JSONPlaceholder.

## Setup

Use Python and install the Google Gen AI SDK:

```shell
python -m pip install google-genai
```

The user lookup example in `02-declaring-functions/calling-modes.py` also requires `requests`:

```shell
python -m pip install requests
```

Set a Gemini API key in the environment before running an example. The SDK reads `GEMINI_API_KEY` when creating a client with `genai.Client()`:

```shell
# macOS or Linux
export GEMINI_API_KEY="your-api-key"

# Windows PowerShell
$env:GEMINI_API_KEY = "your-api-key"
```

Get an API key from [Google AI Studio](https://aistudio.google.com/apikey). Keep it out of source control. For SDK details, see the [Google Gen AI Python SDK documentation](https://googleapis.github.io/python-genai/).

## Running the Examples

Run scripts from the repository root, for example:

```shell
python 01-understanding-fc/your_first_function_call.py
python 03-calling-functions/multi-turn.py
python 04-tool-use/grounding-demo.py
```

Each script contains its own prompt, model configuration, and function or tool implementation. Examples that call Gemini require a valid API key and network access. The code-execution, Google Search, and URL context examples use Gemini-provided tools; availability may depend on the model and API access.

## Tests

The repository does not define a formal automated test suite. `01-understanding-fc/test_setup.py` is a smoke check that sends a request to the Gemini API, so running it requires a configured API key and makes a live API request:

```shell
python 01-understanding-fc/test_setup.py
```

## Instructor

Fikayo Adepoju

Technical Writer | Software Developer       

Check out my other courses on [LinkedIn Learning](https://www.linkedin.com/learning/instructors/).


[0]: # (Replace these placeholder URLs with actual course URLs)

[lil-course-url]: https://www.linkedin.com/learning/gemini-api-tool-and-function-calling
[lil-thumbnail-url]: https://media.licdn.com/dms/image/v2/D4D0DAQFZoM2sv_m26A/learning-public-crop_675_1200/B4DZqUbRsbH4AY-/0/1763426770620?e=2147483647&v=beta&t=-YgMPjJJe5ZwXZXneKJEOaDZ4mT5WD0HUXi_KmajAIw


## Technology Stack

- **Language:** Python
- **AI:** Google Gemini API — function calling, tool use, Google Search grounding
- **Format:** LinkedIn Learning course repository with numbered example scripts (01–04) run individually
