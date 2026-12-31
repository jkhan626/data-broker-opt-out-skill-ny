# New York residents

Read this before pass A when the user lives in New York State. If they live elsewhere, skip this file and follow the standard process.

Checked 2026-12-30. Site behavior and laws change: where a page says something different today, trust the page.

## Why New York is different

New York has no comprehensive consumer privacy law, so a broker can usually refuse a New Yorker's opt-out. Lawmakers considered two bills in the 2025-2026 session. S9088-A, which would let people delete their data from every registered broker with one request, passed the Senate but not the Assembly: https://www.nysenate.gov/legislation/bills/2025/S9088. The broader New York Privacy Act, S3044, stayed in committee. A new session brings new bill numbers. If a law has passed since, tell the user, and test the refusing sites again.

Tell the user this at the start, in a sentence or two, so refusals don't come as a surprise. Some sites still remove listings by choice.

**Never pick another state to get a form through**, even if the user suggests it. It would be a false statement. A past address in another state isn't current residence.

## Order of work

1. **Sites that accept New Yorkers.** Do these first. Within each group, use "Order within High" in `prioritizing.md`.
2. **Google's "Results about you".** Offer to set this up for everyone, early, because the first check takes a few hours. It matters most for listings on sites that refuse.
3. **Sites not tested yet.** Test one form per company or shared form.
4. **Sites that refuse.** Don't spend the user's time there. If the user is listed on one, log it as **Not applicable**, with "known to refuse New Yorkers, not submitted". Never say that a site refused this user unless they asked it and it said no.
5. **Bing.** Report listings that a site refused to remove and that Bing still shows.
6. **Speaking up.** Offer to write to their representatives and find petitions.
7. **Data breach check, and fewer calls and mail.** Offer these at the end.

Companies that aren't known to have the user's information are optional everywhere, and there's more reason to be careful in New York. See "Ask before going past High" in `prioritizing.md`.

## What sites did

One New York resident's results. "Accepted" means that the request went in, not that removal was confirmed.

| Site | Result | Notes |
| --- | --- | --- |
| Spokeo | Accepted | Needs the listing link and an email. The user does the CAPTCHA. Open the emailed link. The page may not show a success message, so check the listing after the 24-48 hours it gives |
| Radaris | Accepted | Use https://radaris.com/control-privacy. The "control my info" route leads to a paid service. It takes one profile link at a time, so look for duplicate profiles. It sends an email link to finish, which can take hours to arrive. That page has a human check and a Confirm button. After it, a page about Radaris and a survey appear: select **Next**, and skip the survey |
| ThatsThem | Accepted | Asks for street address and phone, so the user's yes needs to cover those |
| PeopleConnect (Intelius, TruthFinder, Instant Checkmate, US Search) | Accepted | Use https://suppression.peopleconnect.us, **while the user is there**. First settle the birth date, and check that they can get a code at a phone or email on the listing. The user accepts the terms. It emails a link that lasts 15 minutes, then **requires a birth date**, which can't be changed later, so the user enters it, or gives you a yes for it. Pick the right record, and prove it with a code to a phone or email listed there. **It isn't finished at "Verified":** select **Continue**, change "Displayed" to **Suppressed**, select **Save**, and check that the page now says "suppressed". It hides name searches only, so phone and address searches may still show them |
| MyLife | Accepted | Use https://www.mylife.com/privacyrequest. New York is in its state list, and it says that it takes requests from states without a privacy law at its own discretion. It requires a ZIP code and birth year, so the user's yes needs to cover those. Enter the email, select **Verify Email**, and paste in the emailed code, which works for 24 hours. Find the listing at https://www.mylife.com and add its link. The user does the CAPTCHA. The page then says "Request Submitted!", and a copy arrives by email |
| Whitepages | Accepted, through its help form | Use https://www.whitepages.com/suppression-requests. Get a yes for the phone number first. The form didn't refuse New York, but the phone call it needs never arrived, even with call screening off. Its help form worked instead: the company wrote back the same night that it had removed the listings. See the steps below |
| FastPeopleSearch, CyberBackgroundChecks, SearchPeopleFree, SmartBackgroundChecks, AdvancedBackgroundChecks, PeopleFinders, FamilyTreeNow | Refused | The form rejects New York. All seven also answer emails with an automatic reply saying that they don't take privacy requests by email. The first five belong to one company, Mississippi Tornado Alley LLC. The separate privacy addresses that it and FamilyTreeNow list in California's data broker registry gave the same automatic reply |

These weren't settled on December 30, 2026. Say so, and try them once:

- **BeenVerified:** https://www.beenverified.com/app/optout/search lets you pick NY and says that removal is free, but the search never finished loading. On a later visit it asked for a CAPTCHA first, which the user does. It removes one record online. For more, it says to email privacy@beenverified.com.
- **USPhoneBook:** the form at https://privacy.usphonebook.com/optout says that it's for states with privacy laws. Search the site for the user first, because there's nothing to do if they aren't listed.
- **Nuwber and ClustrMaps:** neither would open, even in Chrome. Don't try to get around a block.

**A second source agrees about refusals.** The [Big Ass Data Broker Opt-Out List](https://github.com/yaelwrites/Big-Ass-Data-Broker-Opt-Out-List), kept by the journalist Yael Grauer, dropped FastPeopleSearch, FamilyTreeNow, USPhoneBook, CyberBackgroundChecks and TruePeopleSearch.com in December 2026, because they don't remove addresses for people in states without a privacy law. So expect USPhoneBook and TruePeopleSearch to refuse too. Try each once, and only if the user is listed there.

Things that trip people up:

- **Whitepages calls the user, and the code is on the web page.** A robot calls and asks for the four-digit code on the screen. A robot can't get past call screening, so **before** the call, the user turns off "Ask Reason for Calling", "Silence", Do Not Disturb and any spam-blocking app, then turns them back on afterwards. Only start the call when they say they're holding the phone. If it doesn't ring, select **I didn't receive a call. Please call again**. Try that once. If it still doesn't ring, check the phone's blocked and recent calls and the carrier's spam app, then stop asking for calls and use the help form. If the user can't take a call, or doesn't want to, go straight to the help form and tell the truth about why.
- **Whitepages help form.** Choose "I need to edit or remove a listing" at https://support.whitepages.com/hc/en-us/requests/new, once the user has approved the message and the reply below, or has said "just handle it". Give the name, email, listing link and what went wrong. **An automatic email then closes the request unless the user answers it,** so reply to that email with the listing link and the same details. The company answered within minutes that the listing was removed, and that it would be gone within 24 hours. Check the link after that. Whitepages keeps the details in its database, marked not to be published, so that the listing doesn't come back.
- **Opting out is free.** Ignore offers of a report, a $1 trial, a membership or paid protection on the way through.

## Testing a site that might refuse

1. Read the form's introduction. "For residents of states with comprehensive privacy legislation" is a warning sign, not a final answer.
2. Submit once with the user's real state, if they've approved that site.
3. If it's refused, copy the exact words into "Result so far", set the status to **Declined**, and move on.
4. Look once for another route on the company's own site, such as a courtesy removal.
5. Email only if the company takes privacy requests by email. Use "their form refused New York" in `removal-requests.md`, once per company. Don't email the seven sites above, unless their privacy page now says that they accept it.

Don't use an appeal, a "right to delete" or a "right to know" form that asks the user to state that they live in a covered state.

## Google "Results about you"

This doesn't depend on the user's state. It hides a page from Google Search when it shows their address, phone or email. The page itself stays up, and other search engines may still show it. Say that clearly, and never record it as a removal by the broker.

**Ask once, then do it for them.** If the one-step start already got a yes, use that and don't ask again. Otherwise, say something like: "Is it OK if I set up Google's 'Results about you' for you? I'd enter your name, home address, phone number and email, so that Google can find search results that show them. Then I'd ask Google to remove the people-search ones." Use the details they've already given, and ask only for what's missing. If they chose to leave out their address or phone number, leave those blank, don't ask again, and use step 7 below for each listing you found. Don't leave this as homework unless they'd rather do it themselves.

After a yes, in the user's Chrome:

1. Open https://myactivity.google.com/results-about-you. Help: https://support.google.com/websearch/answer/12719076. If it asks for a sign-in, label the tab **👉 YOU: Google (sign in)**, and carry on when they've done it.
2. Select **Get started**. Enter the name and email, plus the address (pick the matching suggestion) and phone number if the user approved them. Add past addresses or other numbers if the user gives them.
3. On "Protect your ID numbers", select **Skip for now**. Never enter a Social Security, passport or driver's license number.
4. On "Confirm the details", check every line against what the user gave you. Leave email alerts on, tick the box saying that the info belongs to them, and select **Save**. If anything there isn't theirs, fix it first.
5. The first check usually takes under 6 hours. Record it in the tracker, and tell the user that you'll finish when they come back or ask you to check.
6. When results are ready, open the same page and choose **Request to remove** for each people-search result. The yes in the first step covers those. Ask before removing anything else, such as a work page, a news story or the user's own site.
7. For a listing that isn't shown there, search Google for the name and city, open the three-dot menu beside the result, and choose **Remove result**.
8. Google emails when it finds new results and when it decides on a request. Search the mailbox for these each time you check for replies: mail from google.com that mentions "Results about you" or a removal request. Read each one, and confirm it on the page above by going there directly, because scammers copy Google's emails. An approval may be for "query-based removal". That hides the page only when someone searches for the user's name, so it can still show up in other searches. Tell the user which kind they got. Track decisions in their own rows, named "Google: Site name", then mark the emails read and archive them.

If a broker did remove a listing but Google still shows it, use https://search.google.com/search-console/remove-outdated-content.

## Bing

Bing has no tool like Google's. Its privacy form for blocking results about a name is only for people in Europe, so never use it for a New Yorker. What's open to everyone is Microsoft's general report form, and Microsoft says that it removes results only in a narrow set of circumstances: https://support.microsoft.com/en-us/bing/how-to-report-a-concern-or-contact-bing. Tell the user that this is worth one try and may well be turned down. Nobody has tested it for this skill yet.

1. Search https://www.bing.com for the user's name and city, and with their phone number if they've approved using it. List the people-search results that are really theirs. If there are none, record that and stop.
2. Do this only for listings that the site refused to remove or left up. If a site has already removed the page, Bing normally drops it by itself after a while.
3. Show the user what you'll send, and get one yes for the list. The report gives Microsoft the listing's link and the search that finds it.
4. Open https://www.microsoft.com/digitalsafety/report-a-concern and select **Continue**. Choose **Bing Search**, and enter the link to the listing. For the concern type, choose **Exposure of Sensitive Personal Information**.
5. Describe it truthfully: the page shows the user's home address or phone number without their permission. Answer the questions about the site honestly, including that it refused, if it refused this user. Enter the search terms and "United States".
6. Read the last page before you submit. If it asks for a signature, a legal statement or a CAPTCHA, label the tab **👉 YOU: Bing (finish report)**.
7. Track each one as "Bing: Site name". Don't report the same listing twice.

The page itself stays up either way. Never record this as a removal by the broker.

## Fewer calls and mail

These are free, and open to residents of any state. The user does the steps that ask for sensitive details.

| What | Where | Good to know |
| --- | --- | --- |
| Sales calls | https://www.donotcall.gov or 1-888-382-1222 | Open the emailed link within 72 hours. Calls can take 31 days to stop. It doesn't block scammers, political calls, charities, surveys or debt collectors |
| Preapproved credit and insurance offers | https://www.optoutprescreen.com or 1-888-567-8688 | Five years online, or permanent by mailed form. It may ask for a Social Security number and birth date: the user enters those, never Claude |
| Credit freeze | Links and phone numbers are in `stay-private.md` | Free. It guards against new accounts in the user's name, and doesn't remove listings. The user does it |
| Smaller credit files | https://www.innovis.com/personal/securityFreeze and https://www.chexsystems.com (bank accounts) | Worth adding after identity theft. The user does it |

For phone settings, spam texts, marketing email and New York's telemarketing rules, use `spam-calls-email.md`.

## If someone is in danger

If the user mentions stalking, domestic violence or threats, put this first, and don't ask for details.

- **New York's Address Confidentiality Program** gives people a substitute address and forwards their mail for free. It covers survivors of domestic violence, stalking, sexual offenses, trafficking and kidnapping, people in reproductive health care, and members of their household. They must have left their previous home out of fear for their safety if they apply as a survivor. No proof is needed, only a signed statement: https://dos.ny.gov/address-confidentiality or 1-855-350-4595.
- **LexisNexis** hides records for people at risk. It asks for proof, such as a protective order or a police report: https://consumer.risk.lexisnexis.com/opt or 1-888-497-0011.
- In an emergency, they should call 911.

The user fills in and signs these. Ask before contacting any broker, because some people prefer to get advice from an advocate first.

## Speaking up

When a site refuses, tell the user that New York lawmakers can change this, and offer to help with `speak-up.md`: emails to their representatives, petitions and complaints. Offer it to everyone before you finish.

## Reporting

Count these separately: confirmed removed, submitted, declined because of New York, not submitted because the site is known to refuse, hidden from Google, and hidden from Bing. Offer a recheck, because listings can come back. See "Keep checking" in `stay-private.md`.
