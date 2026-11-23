Bring earlier research into **Podcast planning** so you can search it alongside the new interview. Follow the first exercise with the [fictional Old Town notes file](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/old-town-notes.json). Save it as `old-town-notes.json`.

## Import the sample notes

1. Open **Settings → Data → Import from another platform**.
2. Pick or drag in the JSON file. Pointer detects the format and lists the conversations it found.
3. Leave **Old Town background notes** selected. Open **Destination folder** and choose **Podcast planning**. Selecting an existing folder keeps related conversations together. You can also enter a name for a new folder.
4. Select **Import 1 conversation**, check the result, and select **Done**.
5. Open the notes in Explorer. Find the phrase `bus stop` and keep the notes tab open beside the interview.

![ChatGPT-format import preview with Old Town background notes selected and Podcast planning as the destination](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/import-conversations.png)

For a larger file, use the title search or date filter in the preview, then review the checkboxes and selected count. The result screen reports imported, skipped, or failed items. Use the details there to inspect any failed file.

## Choose the file that matches your source

| Source | Choose |
| --- | --- |
| ChatGPT | The conversation JSON from the extracted data export, commonly `conversations.json`. The preview lists individual chats. |
| DeepSeek conversation export | A supported JSON file containing the conversation data. Choose the conversations you want when the preview lists more than one. |
| DeepSeek export with an index | The extracted `chat_session_index.json` alongside its `chat_sessions` folder. |
| Older Pointer chat-only exports | The legacy conversations-only JSON. |
| Pointer JSON backup | Use **Settings → Data → Import data** for the backup created by **Export data**. [Restore a Pointer backup](https://github.com/experdot/pointer/wiki/Back-Up-and-Move-Data) |

## Import a DeepSeek export with an index

1. Extract the archive. Keep the index and its session files in the same directory layout.

   ```text
   extracted-export/
     chat_session_index.json
     chat_sessions/
       <session-id>.json
   ```

2. Choose **Import from another platform** and select **chat_session_index.json**. Pointer uses the index to show the conversation titles and counts.
3. Select the conversations you need. For example, select **Old Town field notes** and clear **Old Town recording check**. Choose **Podcast planning** as the destination.
4. Select **Import**. Pointer reads the session files for the chosen entries. If an entry fails because a file is missing, verify that its JSON is still under the sibling **chat_sessions** folder and retry that selection.

![A DeepSeek index with two listed chats, one checked, and Podcast planning as the destination](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/import-deepseek-index.png)

**Next** [Export the interview material you want to share](https://github.com/experdot/pointer/wiki/Export-a-Conversation)
