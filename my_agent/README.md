# Search agent (Google ADK)

A single [Google ADK](https://google.github.io/adk-docs/) agent, written in Python, that answers questions with live **Google Search** results. It uses `gemini-3.5-flash`.

## Run it

Put this folder inside a project folder that has a Python environment with `google-adk` installed, then:

```bash
cp my_agent/.env.example my_agent/.env   # then add your Gemini API key
adk web .
```

Open http://127.0.0.1:8000, pick **my_agent**, and ask something current, like *"Where can I find a wide selection of lamps in Bern?"*

You can also run `python -m my_agent.agent` from the parent folder, which asks one built-in question and prints the answer.
