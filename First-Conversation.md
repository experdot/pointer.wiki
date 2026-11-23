Set up a model and start the **Old Town interview**. Have the base URL, API key, and model name for an OpenAI-compatible Chat Completions service.

## Connect a model

1. Select the gear icon in the activity bar to open **Settings**.
2. Open **LLM connections** and select **New configuration**.
3. Give the connection a recognizable **Configuration name**, then enter its **API Base URL**, **API Key**, and **Model name**. Use the API base supplied by your provider, such as an address ending in `/v1`. Pointer appends `/chat/completions`.
4. Select **Test connection**. When it succeeds, select **Set as default**. The button changes to **Default**.

The screenshot shows a local demo service with a sample model. Use the details issued by your own provider.

![LLM connections in Settings showing configuration name, API Base URL, masked API Key, model name, Test connection, and Default](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/connect-a-model.png)

## Start the interview

1. In **Explorer**, select **New conversation**. Right-click the new item and choose **Rename** to name it **Old Town interview**. If you already created a **Podcast planning** folder, you can create the conversation there.
2. Enter this prompt in the message box.

   ```text
   Plan a 20-minute podcast interview about changes in Old Town. Give me a three-part outline.
   ```

3. Select **Send** or press **Enter**. The answer appears as it streams. The example answer follows the neighborhood's timeline. Your model may suggest a different outline.

![The Old Town interview chat with the first prompt and an AI reply organized as a three-part timeline](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/first-conversation.png)

**Next** [Use the composer and message queue](https://github.com/experdot/pointer/wiki/Everyday-Chat)
