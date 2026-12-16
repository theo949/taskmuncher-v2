---
name: "todo-missed"
description: "Life Automation: the user says discovery missed an email that should have become a Proposed card; logs the miss and learns from it."
---

# Discovery missed this

Turns one missed email into something discovery learns from. In this skill "the user" is the person running Life Automation; write to them as "you". Keep it short: three replies at most (a reword adds one).

**Two modes.** *Chat mode* (the user said "discovery missed this" in a chat): run every step and write at the end, as below. *Review mode* (loaded by the review's learnings moment): the user already said which email, so start at Step 1 with their words; do not send a final reply of your own; never write to memory or Trello yourself: queue every save and the card (if any) for the review's wrap-up flush, and hand back to the review's `Anything else?` question. The tone in both modes is light and friendly (`Oops, my bad 🙈`, `Got it 🧠`).

Never send, draft, label, archive or delete any email. Never store health details, finances or other sensitive personal details: for a health sender write `[health sender]` and no specifics.

## Step 1: Find the email
Read `/areas/life-automation.md` (time zone, Trello board, log sheet) and `/areas/life-automation-learnings.md` in one parallel batch. Then find the thread from what the user gave you: a Gmail link (use its thread ID), or words from the subject or sender (search Gmail, newer_than:30d). If several threads match, show up to 3 as a typed menu and let the user pick. Read the chosen thread in full (PLAIN_TEXT).

## Step 2: Why was it missed
Convert the thread ID to hex if needed. Look it up in this order and stop at the first hit:
1. **Skipped** tab (columns found_date, thread_id, reason_code): the reason code is the answer.
2. **Proposals** tab or **Card index** tab: it was not missed, it is already on a card. Tell the user which card and stop.
3. No row: say it was not logged, and name the likeliest reason from the thread itself: it sits in Promotions, Social or Forums (those are never read), it is older than the 21-day log, or it did not match any of discovery's rules (for example: own message last, FYI with no question, automated).

## Step 3: Explain and suggest a rule (one reply)
Show the email in one line, `Found it: <sender> · "<subject>" · <Mon D>`, then why it was skipped in plain words with a fitting emoji (for example `I skipped it because it looked like an automated notice 🤖`). Then write the rule that would have caught it, in one plain sentence based on the email itself (its sender, a word that marks it, its kind), never a guess about the user's life: `Here's how I'd catch it next time:` and the rule in quotes (for example `"Emails that say faktura are bills to pay"`). Options, one per line: `1. Save this rule`, `2. Save it and add the task now`, `3. Let me reword it`, `4. Just log it, no rule`.
- Option 1 saves the rule (Step 5) and logs the miss (Step 4).
- Option 2 does the same and creates the card as `todo-discovery` STEP 3 does (title rules, proposal block with `Confidence: normal`, metadata block, a row in the **Proposals** tab with category `missed`); never touch other lists.
- Option 3 asks `How should I put it?`, then shows the reworded rule the same way with `1. Save it` and `2. Let me reword it`.
- Option 4 only logs the miss (Step 4).
- If the user types words instead of a number, treat them as their own wording of why it mattered or of the rule: reword it into a clear rule and show it with `1. Save it` and `2. Let me reword it`.
After a save, reply `Got it 🧠 I'll catch emails like that from now on.`

## Step 4: Save the miss
Read the learnings file, then memory_append one line (`- [stated] Discovery miss: <date>; <sender address, or domain for a business>; arrived as <direct / self-sent / forwarded / other>; skipped as <reason code or likely reason>; user said: "<their words, short>"`). Create the file with memory_write if it does not exist (frontmatter: name `life-automation-learnings`, description "How the user likes the daily Trello task review run: confirmed preferences and learnings", sources [cowork]).

## Step 5: Save the rule
Only when the user chose to save it in Step 3: memory_append `- [stated] Gmail discovery include: <the rule>` (in review mode, queue it). Discovery's Search plan picks the rule's words and senders up on its next run. Never write a rule the user did not confirm.
**Repeats:** when the user chose option 4, still count the `Discovery miss:` lines (including the new one) with the same reason code, sender address or arrival type; when 3 or more share one, offer that pattern as a rule once (`You've flagged 3 like this. Want a rule? "<rule>"` with `1. Save it` and `2. Skip`).

## Final reply (chat mode only)
One or two lines: what was logged, whether a card was added, and whether a rule was saved.