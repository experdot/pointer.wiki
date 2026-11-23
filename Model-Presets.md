Use a preset to give the **Old Town interview** a consistent brief across prompts. In Pointer, an LLM connection provides the service and model name. A model preset adds a system prompt and sampling settings to a generation.

## Create a podcast preset

1. Open **Settings → Model presets** and select **New configuration**.
2. Name it **Podcast outline**. Enter this **System prompt**.

   ```text
   Help me plan a 20-minute podcast interview. Prefer concrete questions grounded in everyday examples.
   ```

3. Start with the displayed defaults, **Temperature** `0.7` and **Top P** `1.0`. Change a setting as needed for your provider and model. Lower temperature usually reduces variation. Lower Top P narrows the range of likely tokens the model samples from.
4. Return to the interview and select **Podcast outline** in the model preset selector under the message box. You can also use **Set as default** in Settings to use the preset by default.

![Settings showing the Podcast outline model preset, its system prompt, Temperature 0.7, and Top P 1.0](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/model-presets.png)

To compare the result within your existing branch tree, choose **Podcast outline** in the preset selector on an AI reply. Pointer generates another answer from the same point with the selected preset. [Compare conversation branches](https://github.com/experdot/pointer/wiki/Conversation-Branches)

For the initial URL, key, and model setup, follow [Connect a model](https://github.com/experdot/pointer/wiki/First-Conversation).
