Use **Search** to find a passage anywhere in the active workspace. Use the **Find** bar in a conversation to go through matches along its selected branch.

## Search across the workspace

1. Select the magnifying glass in the activity bar or press `Ctrl+Shift+F` on Windows or Linux, or `Cmd+Shift+F` on macOS.
2. Enter `Old Town` in **Search message content…**. If you select text before opening search with the shortcut, Pointer can fill the query with that selection.
3. Results are grouped by conversation, then message, then matching passage. Expand a group to see its matches. **Expand** and **Collapse** manage the result list. Select a passage to open the conversation and highlight the match.
4. Open **Filters** to limit results to user or assistant messages, a time preset, or one or more folders. Select **Podcast planning** or choose **Find in folder** from that folder's context menu. A folder filter includes its descendants.

![Workspace search for Old Town with a conversation and its matching passage expanded](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/workspace-search.png)

Use **Aa** to match case, **.\*** for a regular expression, or **W** to match whole words. For example, *guest* with **W** enabled matches the singular word. To broaden results again, clear the folder filter and return the role and time filters to their full ranges.

## Recover a passage from another branch

1. In **Old Town interview**, select the guest-perspectives branch. Recall a phrase from the timeline branch. In the illustrated case it is `night market`.
2. Search for the phrase in the workspace and expand the **Old Town interview** result. If your model produced different text, search for a phrase that appears only on your timeline branch.
3. Select the matching passage. Pointer opens the matching path and highlights the occurrence. Check the branch counter to see that the timeline is active.
4. Use the path-bar branch picker to return to guest perspectives.

![Selecting the night market match opens the timeline branch and highlights the passage](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/search-other-branch.png)

A result can open a conversation in a preview tab. Use **Keep open** if you want it alongside your other chats. [Work with preview and pinned tabs](https://github.com/experdot/pointer/wiki/Tabs-and-Navigation-History)

## Find within the selected path

1. Open the conversation and choose the branch to read.
2. Press `Ctrl+F` on Windows or Linux, or `Cmd+F` on macOS. Selecting a phrase beforehand can fill the Find field.
3. Search for `guest` or another word in the answer. Repeatedly press **Enter** to move to the next match or **Shift+Enter** for the previous one. The arrows in the bar do the same. **Esc** closes Find.
4. Change **Aa**, **.\***, or **W** in the bar when you need a more specific match.

![The Find bar showing one match for guest on the selected branch and highlighting it in the answer](https://raw.githubusercontent.com/wiki/experdot/pointer/assets/find-on-a-branch.png)

**Next** [Bring earlier research into the same workspace](https://github.com/experdot/pointer/wiki/Import-Conversations)
