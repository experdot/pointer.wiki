Open **Settings → Shortcuts** to see the bindings for your operating system. These are useful while following the **Old Town interview**.

| Action | Windows and Linux | macOS |
| --- | --- | --- |
| New conversation | Ctrl+N | Cmd+N |
| Toggle sidebar | Ctrl+B | Cmd+B |
| Search all conversations | Ctrl+Shift+F | Cmd+Shift+F |
| Find in the current conversation | Ctrl+F | Cmd+F |
| Close tab | Ctrl+W | Cmd+W |
| Next tab | Ctrl+Tab | Ctrl+Tab |

![The Shortcuts tab in Settings showing Windows key bindings for search, tabs, navigation, and reading](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/keyboard-shortcuts.png)

## A model connection fails

Open **Settings → LLM connections** and run **Test connection** for the selected model. Check the API base URL, including any provider-specific path, the API key, and the exact model name. Use an OpenAI-compatible Chat Completions service. If the error cites a rate limit, quota, or permissions, check those for the key and model at your provider.

If your first message stays in the composer, confirm that you have a working connection set as **Default**. Check the model selected under the message box and read any error shown in the chat. If generation stopped with a queued prompt waiting, look for **Resume queue**.

## A conversation or search match is missing

Check the active **Account** and **Workspace** in the activity bar. For global search, clear any role, date, and folder filters you no longer need. For Find within a conversation, switch to the branch where you expect the text. You can use **Workspace → Open in file manager** to locate the underlying conversation files. [Search the workspace and the active branch](https://github.com/experdot/pointer/wiki/Search)

## The package behaves differently on your platform

Match the release asset to your operating system and architecture. On supported builds, open **Settings → About** and select **Check for updates**. For the current macOS test packages, download and install updates manually. [See the installation options](https://github.com/experdot/pointer/wiki/Installation)

If the issue persists, include your Pointer version, operating system, and the steps to reproduce it when reporting it. Remove credentials and private conversation details from the report. [Pointer Issues](https://github.com/experdot/pointer/issues)
