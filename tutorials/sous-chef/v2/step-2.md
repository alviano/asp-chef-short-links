# Connect the Assistant

The assistant needs a server that runs the language model. Use the one that you prefer:

- **You have none?** We suggest [OpenRouter](https://openrouter.ai), that has free models. The assistant above is already set for it, with the model `openrouter/free`: go on with the key.
- **You have one?** It can be OpenAI, Groq, Ollama on your computer, the server of your university (vLLM and others with the API of OpenAI)... Open the **Options** of the assistant, write its address in **Server URL**, as `https://api.openai.com/v1`.

## The key

1. Get a key from your server. On OpenRouter, create an account and then a key in [this page](https://openrouter.ai/keys).
2. In the assistant, click **Add it above**: there is a new ingredient, **@LLMs/Register API Key**, with the address of your server.
3. Write the key there, and click **Enable for this session only**. The browser forgets it when you close the tab.
4. Did you change the server? Then the model must change too: a red message says so. Click the name of the model, above the chat, and choose one of the list.

The key is never saved in the recipe, nor in its links. But what you ask goes to the server with your recipe, and who runs the model may keep it, above all if it is free: no private data here.

## Good to know

- `openrouter/free` is a free model chosen by OpenRouter, maybe a different one at each question. Are the answers poor? Choose a precise one: the free ones end with `:free`.
- **Free models have limits.** On OpenRouter they are 20 requests in a minute and 50 in a day, and one question can take a few. The free plan of Groq limits the words of each minute, and one question with a recipe can already be too much for it.
- Ollama needs no key. The documentation of the assistant tells how to start it.
