# Sending and organizing email

An email connector lets you send the opt-out emails, read the replies, and keep all of it out of the user's main inbox. These steps work for any provider. Only the words differ.

## Which connector

Use the one for the mailbox the user wants to send from:

| Mailbox | Connector |
| --- | --- |
| Gmail or Google Workspace | Gmail |
| Outlook or Microsoft 365 | Microsoft 365 |
| Another provider | Look in the connector directory for the provider's name |

If one is already connected, use it. If not, help the user connect it: open Plugins in Claude, search for the connector, select connect, and sign in. A work or school account may need an administrator's approval. Personal opt-outs usually belong in a personal mailbox, so if the connected account looks like a work one, check before using it.

Don't use marketing or bulk-mail services. These are personal requests and should come from the person's own address.

## Check what it can do

Connectors differ, and an administrator can turn actions off. Look at the actions you really have:

| You need to | If you can't |
| --- | --- |
| Search and read mail | Ask the user to forward or paste replies |
| Send mail | Create drafts for the user to send. If you can't do that either, give the text to paste |
| Create a label or folder | Ask the user to create it, and tell them the name |
| Label or move messages | Ask the user to select and move them |
| Mark messages read and archive them | Do it in the mailbox's website through Chrome, or ask the user |
| See the Spam folder | Open Spam in the mailbox's website through Chrome, or ask the user to look |
| Create a filter or rule | Sort the mail yourself after each batch, and offer the steps for making a rule |

Tell the user in one line what you'll handle and what's left to them.

## Send the emails

1. **Show everything once:** the text, and the full list of companies and addresses. If some emails are different, show those too.
2. **Get one yes for the list.** Then send them all without asking again. A new recipient or a change to the text needs a new yes.
3. **Send each email separately.** One company per message, with no CC or BCC.
4. **Send in batches of about 20**, High priority first. Stop if the provider reports a limit, record where you stopped, and carry on the next day.
5. **Check that they went.** Look for bounces after each batch, and update the tracker.

Use the subject line from `removal-requests.md` unless a company asks for another one. Replies usually keep it, which makes them easy to sort.

Never send the same company a second first request. Check the tracker and the sent mail first.

The app may ask the user to approve each email, depending on their settings. That's their choice to make. Don't suggest turning approvals off to go faster.

## Keep it out of the main inbox

Ask once, before the first form or email goes out, unless the one-step start already got a yes: "Can I keep your inbox tidy while I do this? I'd read the emails this brings in, including Google's and any that land in Spam, put them in their own folder, then mark them read and archive them once they're dealt with. I won't delete anything." If they agree, set it up before you send. That yes covers mail about this work only, for as long as the work goes on.

### 1. Make one place for it

Create a single label or folder called **Data Broker Opt-Outs**. Check first, and use it if it already exists.

| Idea | Gmail | Outlook | Others |
| --- | --- | --- | --- |
| A place for the mail | Label | Folder | Label or folder |
| Move it out of the inbox | Add the label, then remove it from the inbox (archive) | Move it to the folder | Whichever the provider uses |
| Do it automatically | Filter | Inbox rule | Filter or rule |

In Outlook, use a folder instead of a category. A category only tags the message and leaves it in the inbox.

### 2. Sort new mail automatically

If you can create a filter or rule, make a narrow one. If the one-step start got a yes for it, save it and tell the user what it does. Otherwise, show it to the user before you save it.

- **Match:** the subject line you used on the requests, or mail from the exact addresses you wrote to.
- **Do:** apply the label or move to the folder, and keep it out of the inbox.
- **Leave it unread**, so new replies are easy to see.
- **Don't** delete, forward, mark as read or mark as spam.

Avoid matching common words such as "privacy", "request" or "verify". They'd hide mail the user needs, such as messages from their bank. For the same reason, don't match everything from a shared privacy-request service. Sort those by hand.

Check that it works with the next reply that arrives.

### 3. Go through the mail

Do this yourself after each batch, each time the user comes back, and once more before you finish. Some mail won't match the rule, such as confirmations sent from a different address.

1. **Search the whole mailbox** for each company in the tracker, and for words such as "opt out", "deletion request" and "confirm your request".
2. **Search for Google's emails** about "Results about you" and removal requests, and for replies from officials, petitions, Do Not Call and Microsoft, if the user did those steps.
3. **Search Spam** for the same things. Some connectors hide Spam completely. Claude's Gmail connector does: it leaves those messages out, and may only say how many it skipped. So an empty result doesn't mean that Spam is empty. Open the mailbox in the user's Chrome and search there with `in:spam`. Read only what matches this work. If a real reply is there, use "Not spam" on that one message. Treat links in it with extra care, using "Is it safe to open?" in `confirming-by-email.md`.
4. **Deal with each message first:** open the confirmation link, record the answer, or tell the user what's needed.
5. **Then tidy it:** add the label or move it to the folder, mark it read, and archive it so it leaves the inbox. Do the same for the emails you sent, where the provider allows it.
6. **Leave it unread in the inbox** if it still needs the user, and say so in your report.

Open a message if you can't tell what it is. Touch it only if it belongs to this work. Never delete anything. Tell the user how many messages you filed, and how many you found in Spam.

If you aren't sure that a message is part of this, leave it where it is.

### 4. Keep important things visible

Out of the inbox can mean out of mind, so you have to be the reminder:

- Check the whole mailbox after every form and every batch, as described in `confirming-by-email.md`. Confirmation links can expire within minutes.
- Tell the user about anything that needs them, with the company's name and what to do.
- If an expected email is missing, check Spam. If you can't see that folder, ask the user to look there.

### 5. When it's finished

Offer to remove the filter or rule. Keep the folder and its messages, because they're the record of what was sent. Don't delete anything.
