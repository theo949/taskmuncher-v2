---
name: "todo-footer"
description: "Lets the user keep, change or remove the one-line footer Task Muncher adds to emails it drafts. Use only when the user types /todo-footer or asks to change or remove the email footer."
---

# /todo-footer: keep, change or remove the email footer

Task Muncher adds a one-line footer to every email it drafts for the user. By default it reads `✨ Drafted with Task Muncher, a Claude plugin: https://github.com/theo949/taskmuncher`. This skill lets the user keep it, replace it with their own text, or remove it. It changes one line in the user's settings and nothing else. It never sends, drafts or edits any email.

## Steps
1. Read the memory file "Life Automation settings" (path: /areas/life-automation.md). If it does not exist, say in one line that Task Muncher is not set up yet and that typing `/todo` starts setup, then stop. Find the line starting `Email footer:` (no such line means the default footer is in use).
2. Send ONE message with the current footer and the menu, nothing else:
   - The current state: `Your emails currently end with: <the footer text>` for the default or a custom footer, or `Your emails currently have no footer.`
   - A blank line, then the menu, one option per line, with the circled digits ① ② ③:
     `① Keep the default footer`
     `② Use my own footer text`
     `③ Remove the footer`
   - A blank line and the last line `Your pick, 1 to 3?`
3. Act on the answer:
   - **1:** write the line `Email footer: default` (replacing any other `Email footer:` line). Confirm in one line.
   - **2:** ask in one message `What should the footer say? It goes on its own line at the very end of each email you send through Task Muncher.` Use the user's next message as the exact text. If it is empty or only whitespace, treat it as option 3. Write the line `Email footer: custom: <the text>` (replacing any other `Email footer:` line). Show the result as `Your emails will end with: <the text>` and confirm.
   - **3:** write the line `Email footer: off`. Confirm in one line that emails will have no footer.
   - Anything else the user types that is not 1, 2 or 3: if it is clearly new footer text, treat it as option 2 with that text; otherwise ask the question again once.
4. Save with memory_str_replace when an `Email footer:` line exists, otherwise memory_append of the new line. Never rewrite the rest of the file. If the save fails, say so in one line and do not claim the change was made.

## Rules
- The footer applies to emails drafted from now on. Emails already sent or already in a draft the user has not approved keep what they have. A draft on screen can still be changed by typing the change.
- The user may translate or reword a custom footer at any time by running the command again.
- Removing the footer changes nothing else: drafts are still shown in full and nothing is sent without the user's approval.
- Never add a footer, link or promotional text of your own to a custom footer, and never argue with the user about removing the footer.
