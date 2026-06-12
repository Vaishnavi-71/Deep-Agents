# Deep Agents Demo

This notebook demonstrates how to create a **Deep Agent** using the `deepagents` package with LangChain models and simple tools.

## Project Overview

The project shows how an AI agent can use tools while answering user questions. It includes:

- A simple weather tool
- A simple internet search tool
- Deep Agent creation using `create_deep_agent`
- Gemini model usage
- OpenAI/OpenRouter model usage
- Agent invocation with user messages

## Tech Stack

- Python
- Google Colab
- LangChain
- DeepAgents
- Gemini API
- OpenAI/OpenRouter API

## Installation

Run these commands in Google Colab:

```python
pip install -U langchain
pip install -U langchain-google-genai
pip install -qU deepagents langchain-google-genai
pip install langchain-openai
```

## Required API Keys

Store these keys in Google Colab secrets:

```text
GEMINI_API_KEY
OPENAI_API_KEY
```

## How It Works

1. Import required packages.
2. Define tools such as `get_weather()` and `internet_search()`.
3. Load API keys from Google Colab userdata.
4. Create a Deep Agent using `create_deep_agent()`.
5. Invoke the agent with a user question.
6. Print the final AI response.

## Example Usage

```python
agent.invoke(
    {"messages": [{"role": "user", "content": "what is the weather in sf"}]}
)
```

Another example:

```python
response = agent.invoke({
    "messages": [{"role": "user", "content": "What is the current status of Mars exploration?"}]
})
print(response["messages"][-1].content)
```

## Output

The notebook returns an AI-generated answer based on the user query and available tools.

## Note

The `internet_search()` function in this notebook is a demo tool. It only returns a placeholder string and does not perform real web search unless replaced with an actual search API.
