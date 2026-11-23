Bring earlier research into **Podcast planning** so you can search it alongside the new interview. Follow the steps with this [fictional Old Town notes file](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/old-town-notes.json). Save it as `old-town-notes.json`.

## Import the notes

1. Open **Settings → Data → Import from another platform**.
2. Pick or drag in the JSON file. Pointer detects the format and shows the available conversations.
3. Select **Old Town background notes** and choose **Podcast planning** in **Destination folder**.
4. Select **Import 1 conversation**. Check the result and select **Done**.
5. Return to Explorer and open the notes in your chosen folder. Search for `bus stop` to find a detail in the imported research notes.

![Import preview with one ChatGPT-format Old Town background notes conversation selected and Podcast planning as the destination](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/import-conversations.png)

## Use an export you already have

| Source | File to select |
| --- | --- |
| ChatGPT | The conversation JSON file from the extracted ChatGPT data export, commonly `conversations.json`. |
| DeepSeek | A supported conversation JSON file. For the newer export with `chat_session_index.json`, extract the archive first, keep the sibling `chat_sessions` folder in place, and select the index file. |
| Older Pointer exports | The legacy conversations-only JSON file. |

For the backup JSON created by the current **Export data** command, use the [Import data restore flow](https://github.com/experdot/pointer/wiki/Back-Up-and-Move-Data).

**Next** [Share your preferred interview outline](https://github.com/experdot/pointer/wiki/Export-a-Conversation)
