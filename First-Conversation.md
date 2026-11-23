Connect your first model and start the **Old Town interview**. You will ask for a three-part outline for a 20-minute podcast about neighborhood changes.

## Connect a model

1. Select the gear near the bottom of the activity bar to open **Settings**. Select **LLM connections → New configuration**.
2. Enter a recognizable **Configuration name**. This is the label you will see in the composer. Fill in **API Base URL**, **API Key**, and **Model name** with the values for your provider.
3. The base URL includes the provider's API prefix, such as `/v1`. Pointer appends `/chat/completions` when sending a request. Choose a model from the list when the provider supplies one, or type its exact model ID.
4. Select **Test connection**. It sends a small request using the model you chose. When it succeeds, select **Set as default**. The button changes to **Default**.
5. Return to the conversation and check the model label under the message box before sending.

![Settings showing the connection name, API base URL, masked API key, model name, Test connection, and Default](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/connect-a-model.png)

The screenshot uses a local demo service with an example model. Use the base URL and credentials supplied by your provider. If the test fails, check the exact error and follow [connection troubleshooting](https://github.com/experdot/pointer/wiki/Shortcuts-and-Troubleshooting).

## Send the opening prompt

1. In **Explorer**, select **New conversation**. You can also use the **+** in the tab bar or press `Ctrl+N` on Windows or Linux, or `Cmd+N` on macOS.
2. To call the chat **Old Town interview**, right-click its row in Explorer and choose **Rename**, or hover over the title at the top of the chat and click the edit icon.
3. Enter this prompt in the message box.

   ```text
   Plan a 20-minute podcast interview about changes in Old Town. Give me a three-part outline.
   ```

4. Select **Send** or press **Enter**. Pointer shows the answer as it streams. The illustrated first answer follows the neighborhood's timeline. Your model may suggest a different structure.

![The first Old Town interview prompt and its three-part outline, with Explorer, tabs, path bar, and composer visible](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/first-conversation.png)

## Know where to look next

| Area | What you can do there |
| --- | --- |
| Activity bar at far left | Open Explorer, Search, Workspace, Settings, or Account. |
| Explorer beside it | Open conversations, create folders, and organize the project. |
| Tabs at the top | Switch between chats and other editors. Use the arrows to the left for visit history. |
| Conversation header | Rename or star the chat, collapse messages, and start an export. |
| Path bar under the header | Open the outline, jump to a message or a branch, and move by one visible message. |
| Composer at the bottom | Choose a model and preset, add an image, and send or queue a prompt. |

**Next** [Use the composer, message actions, and queue](https://github.com/experdot/pointer/wiki/Everyday-Chat)
