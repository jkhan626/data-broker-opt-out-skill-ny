# Data broker opt-out skill for New Yorkers

A Claude skill that finds the people-search sites showing your address and phone number, and gets you removed where the site allows it. Say yes once, and Claude handles the rest. There's nothing to code.

This is a New York version of [ghostayame/data-broker-opt-out-skill](https://github.com/ghostayame/data-broker-opt-out-skill), which did the hard work. Thank you to its authors.

## Quick start

Open a new chat in [Claude Desktop](https://claude.com/download) and paste this:

> https://github.com/jkhan626/data-broker-opt-out-skill-ny
>
> Do it for me.

That's it. You need a computer with Claude Desktop, but you don't need to install the skill. Claude reads the instructions here, asks you one set of questions, and gets to work. **Say "yes, just handle it" and it won't keep asking:** it sends the requests, answers the replies, follows up, reports obvious spam, and can keep checking for two weeks, then turns the checks off. You can leave out any part, or stop at any time. It renames any tab that needs you to start with **👉 YOU**.

Only have a phone? Claude can't fill in the forms from there, but it can search for you, then give you links and ready-to-paste requests to send yourself.

It works best with [Claude in Chrome](https://support.claude.com/en/articles/12012173) and your [email](#email) connected. If they aren't, Claude shows you how. If you'd like Claude to have the skill in every chat, you can also [install it](#install-it).

## For Claude: when someone shares this link

If the user shared this link and asked you to do it, start now. They don't need to install anything first.

1. Read [SKILL.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/SKILL.md) in full, and follow it from "One-step start". If a tool returns only a summary, get the full text from the raw link, or by downloading this repo.
2. When it names a file in `references/`, read it from this list:
   - [breach-check.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/breach-check.md)
   - [captchas-and-tabs.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/captchas-and-tabs.md)
   - [confirming-by-email.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/confirming-by-email.md)
   - [email-connector.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/email-connector.md)
   - [family.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/family.md)
   - [finding-listings.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/finding-listings.md)
   - [loading-the-list.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/loading-the-list.md)
   - [new-york.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/new-york.md)
   - [prioritizing.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/prioritizing.md)
   - [removal-requests.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/removal-requests.md)
   - [reply-handling.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/reply-handling.md)
   - [spam-calls-email.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/spam-calls-email.md)
   - [speak-up.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/speak-up.md)
   - [stay-private.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/stay-private.md)
   - [tracker.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/tracker.md)
   - [troubleshooting.md](https://raw.githubusercontent.com/jkhan626/data-broker-opt-out-skill-ny/main/data-broker-opt-out-ny/references/troubleshooting.md)
3. If you can't open the raw links, ask the user to [install the skill](#install-it) instead.

"Do it" means start: ask the questions in one message. It doesn't approve sending their details anywhere. That takes the one yes described in SKILL.md, and after that yes, just handle it without asking again.

## What's different for New York

New York has no broad consumer privacy law, so some sites refuse New Yorkers. In a test on December 30, 2026, thirteen sites or site groups were tried: six accepted the request and seven refused. Accepted doesn't always mean removed. This version:

- Starts with sites that accept New Yorkers.
- Doesn't waste your time on sites known to refuse, or on emails they don't read.
- Sets up Google's free "Results about you" tool for you, once you say it's OK, to hide the listings that stay up. The page still exists, but it's harder to find.
- Tries Bing too. Bing has no tool like Google's for New Yorkers, only a report form that often doesn't lead to removal, so Claude tells you that before you decide.
- **Asks before contacting companies that may not have your information.** It could remove more, but it also gives them your name, email and city. You choose.
- Checks whether your email was in a data breach, and lists the passwords for you to change.
- Helps cut down on spam calls, texts, marketing email and junk mail. It can't stop scammers completely.
- **Helps you stay private from now on, for free.** Claude walks you through freezing your credit, locking your phone number against thieves and fixing leaked passwords, and checks again later for listings that come back. If you want more, it can help you hide your real email and phone number, blur your home on Google Maps, and stop apps from tracking you.
- **Tidies up after itself.** Claude goes through the emails this brings in, including Google's and any in your Spam folder, then marks them read and archives them. It never deletes them.
- **Helps you change the law.** Claude finds your state and federal representatives, writes and sends the emails you approve, finds petitions and gets them ready for you to sign.
- Never claims that you live in another state.

**Built on [data-brokers-list](https://github.com/cvs0/data-brokers-list) by [cvs0](https://github.com/cvs0) and its [contributors](https://github.com/cvs0/data-brokers-list/graphs/contributors).** Their open list tells this skill which brokers exist and where to opt out. If the skill helps you, please give their project a star.

## Help change the law

New Yorkers get refused because the state has no law that stops it. In June 2026 the State Senate passed a bill, [S9088-A](https://www.nysenate.gov/legislation/bills/2025/S9088), that would let you tell every registered data broker to delete your information with one request. The Assembly didn't vote on it, so it has to be introduced again.

Lawmakers need to hear from New Yorkers. It takes a few minutes. Say:

> I live in New York. Email my representatives about data brokers, and find petitions I can sign.

You see every email before it goes out, and you press the button on each petition.

## How it works

To begin, Claude asks for your **full name**, your **city and state**, and your **email address**. It starts with people-search sites, because anyone can see those. You can also ask for another **category**: Background checks, Marketing, Credit and financial, Public records, or Other.

1. **Find.** Claude searches the web and the major people-search sites, and lists each one that shows your information: what it shows, and the exact opt-out link. It looks each site up across every category in the broker list to find that link, and checks the site itself if there's no entry. Sites that visibly have your data are marked **High priority**. Then you choose whether to go further. If you do, Claude ranks the rest of the category you picked: the biggest and most visible sites are **Medium**, and the others are **Low**. These companies aren't known to have your information.
2. **Write.** You get a ready-to-send request for each site, in the format it needs: a form, an email, or a link to visit and confirm.
3. **Connect.** Claude helps you connect Chrome and your email, if they aren't connected yet.
4. **Submit.** Claude starts with the High sites, goes on to Medium and Low only if you chose them, and submits your request to each site. If you said "just handle it", it sends the emails too, and tells you afterwards. If you'd rather see them first, say so, and you approve the text and the list once. Then it finds each confirmation email, opens the link or enters the code, finishes any steps left, and keeps a tracker, so you can stop and carry on later.
5. **Speak up.** Claude offers to contact your representatives and find petitions, so that New York gets a law like other states have.

The broker list is loaded fresh from [cvs0/data-brokers-list](https://github.com/cvs0/data-brokers-list/tree/main/brokers) every time.

## What it can't do

- **Guarantee removal.** A company may decline, or ignore a request.
- **Keep you off for good.** Data can come back when a broker collects it again. Recheck after 30 days, then every 60 to 90.
- **Do the human parts.** You complete "I'm not a robot" checks (CAPTCHAs), legal certifications and terms. Claude fills in everything else, gathers them so you can do several at once, and renames those tabs to start with **👉 YOU**, so you can see which ones need you.
- **Handle ID.** It won't enter Social Security numbers, ID documents, passwords or payment details.
- **Give legal advice.**

## What you need

| | Needed for | Notes |
| --- | --- | --- |
| [Claude Desktop](https://claude.com/download) | Everything | Skills work on every plan |
| "Code execution and file creation" turned on | Skills | In Settings > Capabilities. Claude needs this to load skills; you don't write or run any code |
| [Claude in Chrome](https://support.claude.com/en/articles/12012173) | Checking sites and filling in forms | Paid plans. Connect it before you start. Many people-search sites refuse Claude's built-in browser, so that's only a backup |
| An email [connector](https://claude.com/docs/connectors/getting-started) | Sending requests, reading replies and keeping them out of your inbox | Recommended. See "Email" below |

Without a browser or email connection, the skill searches the web and gives you the links and ready-to-paste requests to send yourself.

## Email

Many companies take opt-outs by email, and most confirm by email. With a connector, Claude can send the requests, read the replies and file them for you.

| Your mailbox | Connector | Good to know |
| --- | --- | --- |
| Gmail or Google Workspace | [Gmail](https://claude.com/docs/connectors/google/gmail) | On Team and Enterprise plans, an owner turns it on first |
| Outlook or Microsoft 365 | [Microsoft 365](https://claude.com/docs/connectors/microsoft/365) | Work and school accounts need an administrator's approval. Personal Outlook.com and Hotmail accounts may only be offered on individual plans |
| Another provider | Search the connector directory | Examples are Fastmail and Titan Email. What each can do varies |

**Your inbox stays clear.** Claude offers to keep everything in one label or folder called "Data Broker Opt-Outs". If your connector can create a filter or rule, new replies go there automatically. If not, Claude sorts them after each batch. With your OK, it also checks Spam for replies that went there by mistake, and marks each email read and archives it once it's dealt with. Anything that still needs you stays unread. It never deletes your mail.

**You stay in control.** Depending on your settings, Claude may ask you to approve each email in the app as well.

## Install it

This is optional. Install it if you want Claude to have the skill in every chat, or if pasting the link didn't work.

1. Download [data-broker-opt-out-ny.skill](https://github.com/jkhan626/data-broker-opt-out-skill-ny/releases/latest/download/data-broker-opt-out-ny.skill).
2. In Claude Desktop, open **Plugins** in the sidebar.
3. Select **Add**, then **Upload plugin**, and choose the file.
4. Check that it's turned on under **Your plugins**.

If your sidebar says **Customize** instead, go to **Customize > Skills**, select **+**, then **Create skill**, then **Upload a skill**.

On Team and Enterprise plans, an owner may need to allow uploads. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for current steps.

## Start

Open a new chat and say:

> Help me find and remove my personal information from data brokers.

You can also ask for one step at a time:

> Search the internet for everything you can find about me, and list every data broker and people-search site exposing my information.

> Write me the exact removal request to send to each of these sites.

> Now use Chrome to go to each site and submit my request. Send the emails from my connected account, and keep the replies out of my inbox.

If you mainly want less spam:

> I live in New York. Help me cut down on spam calls, texts and emails.

To check for data breaches:

> Check whether my email was in a data breach, and tell me which passwords to change.

To give out less of your information from now on:

> Help me hide my real email and phone number, and freeze my credit.

To help a relative:

> Help my mother remove her information from data brokers. She's asked me to, and she's here with me.

Later, to carry on:

> Continue my data broker opt-outs. Here's my tracker.

Connect Chrome and your email before you start. Keep Chrome open while Claude works, and expect it to ask you to allow some sites. If Claude has a "Preferred browser" setting in your app, choose Claude in Chrome.

## Your privacy

- The skill contains no personal information and sends nothing to its authors.
- Your details go to Claude, and to each company your yes covers. A company needs something to match your record, so the skill uses your name, email, city and state. It gives your address, ZIP code, phone number or birth year only if you've provided it for this, and only to Google or a site that requires it.
- Contacting companies that may not have your information is optional, because each request gives them your name, email, city and state.
- The breach check sends your email address to [Have I Been Pwned](https://haveibeenpwned.com), after you say it's OK. Claude never asks for your passwords.
- Your city and state are used to pick out the right listings and match records.
- Searching for yourself puts your name and city into search engines and the sites being checked.
- The tracker stays in your own account unless you share it.
- Browsers and email carry risks when an AI uses them. Read Anthropic's [guide to using Claude in Chrome safely](https://support.claude.com/en/articles/12902428) first.
- Use it only for yourself, or for someone who has authorized you.

## Using it with family

The easiest way is for each person to paste the link into their own Claude, and use their own email and Chrome. If you're helping someone, make sure they've agreed, and do one person at a time. Claude keeps a separate tracker for each person.

## Good to know

- California runs [DROP](https://privacy.ca.gov/drop/), a free service that lets its residents send one deletion request to registered data brokers. It's separate from this skill.
- **Credit and financial** opt-outs mostly cover marketing offers. They're separate from credit freezes, disputes and credit reports.

## Credits

**The broker list** is the work of [cvs0](https://github.com/cvs0) and the [contributors](https://github.com/cvs0/data-brokers-list/graphs/contributors) to [data-brokers-list](https://github.com/cvs0/data-brokers-list). Thank you to everyone who collects, checks and updates it. This skill depends on that work to find opt-out pages.

- **License:** the project's own text and organization are under the [MIT License](https://github.com/cvs0/data-brokers-list/blob/main/LICENSE), Copyright (c) 2026 cvs0.
- **Its sources:** the list credits other datasets, which keep their own terms. See its [NOTICE](https://github.com/cvs0/data-brokers-list/blob/main/NOTICE).
- **How it's used here:** the skill reads the list live. This repo doesn't include a copy.
- **To add or fix a broker:** contribute to that project, so everyone who uses the list benefits.

**Other projects we learned from.** This skill doesn't include their code or text:

- [Big Ass Data Broker Opt-Out List](https://github.com/yaelwrites/Big-Ass-Data-Broker-Opt-Out-List) by Yael Grauer: a long-running guide, updated often. It confirmed which sites refuse people in states without a privacy law.
- [remove-your-data](https://github.com/k7cfo/remove-your-data) by Nick Newsom: a skill for people in any country. It prompted the family guide and stricter rechecks.
- [f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) by [gary23w](https://github.com/gary23w): a free Python program that writes and sends legal deletion letters to registered data brokers.

This is an independent project. It isn't affiliated with or endorsed by Anthropic, data-brokers-list or any company on the list.

## License

[MIT](LICENSE)
