# New York residents

Read this before pass A when the user lives in New York State. If they live elsewhere, skip this file and follow the standard process.

Checked 2026-12-30. Site behavior and laws change: where a page says something different today, trust the page.

## Why New York is different

New York has no comprehensive consumer privacy law, so a broker can usually refuse a New Yorker's opt-out. The New York Privacy Act (S3044, 2025-2026 session) was still in a Senate committee when checked: https://www.nysenate.gov/legislation/bills/2025/S3044. A new session may bring a new bill number. If a law has passed since, tell the user, and test the refusing sites again.

Tell the user this at the start, in a sentence or two, so refusals don't come as a surprise. Some sites still remove listings by choice.

**Never pick another state to get a form through**, even if the user suggests it. It would be a false statement. A past address in another state isn't current residence.

## Order of work

1. **Sites that accept New Yorkers.** Do these first.
2. **Google's "Results about you".** Do this for everyone. It matters most for listings on sites that refuse.
3. **Sites not tested yet.** Test one form per company or shared form.
4. **Sites that refuse.** Log them, and don't spend the user's time there.
5. **Fewer calls and mail.** Offer this at the end.

## What sites did

One New York resident's results. "Accepted" means that the request went in, not that removal was confirmed.

| Site | Result | Notes |
| --- | --- | --- |
| Spokeo | Accepted | Needs the listing link and an email. The user does the CAPTCHA. Open the emailed link. The page may not show a success message, so check the listing after the 24-48 hours it gives |
| Radaris | Accepted | Use https://radaris.com/control-privacy. The "control my info" route leads to a paid service. It takes one profile link at a time, so look for duplicate profiles. It sends an email link to finish |
| ThatsThem | Accepted | Asks for street address and phone, so get a yes for those first |
| FastPeopleSearch, CyberBackgroundChecks, SearchPeopleFree, SmartBackgroundChecks, AdvancedBackgroundChecks, PeopleFinders, FamilyTreeNow | Refused | The form rejects New York. All seven also answer emails with an automatic reply saying that they don't take privacy requests by email. The first five belong to one company, Mississippi Tornado Alley LLC. The separate privacy addresses that it and FamilyTreeNow list in California's data broker registry gave the same automatic reply |

BeenVerified, Whitepages, MyLife, Nuwber, USPhoneBook, ClustrMaps and the PeopleConnect sites (Intelius, TruthFinder, Instant Checkmate) weren't tested. Say so, and try them.

## Testing a site that might refuse

1. Read the form's introduction. "For residents of states with comprehensive privacy legislation" is a warning sign, not a final answer.
2. Submit once with the user's real state, if they've approved that site.
3. If it's refused, copy the exact words into "Result so far", set the status to **Declined**, and move on.
4. Look once for another route on the company's own site, such as a courtesy removal.
5. Email only if the company takes privacy requests by email. Use "their form refused New York" in `removal-requests.md`, once per company. Don't email the seven sites above, unless their privacy page now says that they accept it.

Don't use an appeal, a "right to delete" or a "right to know" form that asks the user to state that they live in a covered state.

## Google "Results about you"

This doesn't depend on the user's state. It hides a page from Google Search when it shows their address, phone or email. The page itself stays up, and other search engines may still show it. Say that clearly, and never record it as a removal by the broker.

1. The user signs in to their own Google Account and opens https://myactivity.google.com/results-about-you. Help: https://support.google.com/websearch/answer/12719076
2. They enter their name, addresses, phone numbers and emails, and turn on notifications. The form also offers fields for Social Security, passport and driver's license numbers. These are optional: never enter them.
3. In "To review", they pick **Request to remove** for each people-search result. Label the tab **👉 YOU: Google (review results)** if they need to do it.
4. For a listing that isn't shown there, search Google for the name and city, open the three-dot menu beside the result, and choose **Remove result**.
5. Google emails its decision. Track these in their own rows, named "Google: Site name".

If a broker did remove a listing but Google still shows it, use https://search.google.com/search-console/remove-outdated-content.

## Fewer calls and mail

These are free, and open to residents of any state. The user does the steps that ask for sensitive details.

| What | Where | Good to know |
| --- | --- | --- |
| Sales calls | https://www.donotcall.gov or 1-888-382-1222 | Open the emailed link within 72 hours. Calls can take 31 days to stop. It doesn't block scammers, political calls, charities, surveys or debt collectors |
| Preapproved credit and insurance offers | https://www.optoutprescreen.com or 1-888-567-8688 | Five years online, or permanent by mailed form. It may ask for a Social Security number and birth date: the user enters those, never Claude |
| Credit freeze | Each bureau's own site: Equifax, Experian, TransUnion | Free. It guards against new accounts in the user's name, and doesn't remove listings. The user does it |

For phone settings, spam texts, marketing email and New York's telemarketing rules, use `spam-calls-email.md`.

## If the user wants the law changed

The lead sponsor of S3044 was Senator Kristen Gonzalez, and the Assembly version was A8158. The user can find their own senator at https://www.nysenate.gov/find-my-senator and their Assembly member at https://nyassembly.gov/mem/search/. Check whether their senator already sponsors the bill, so the message thanks them or asks them to join.

Offer to draft a short email in the user's name with what happened to them. Show it, and send it only after a yes. Include their name and ZIP code, which show that they live in the district. Leave out the street address and phone number unless they want them in.

## Reporting

Count these separately: confirmed removed, submitted, declined because of New York, and hidden from Google. Offer a recheck in about three months, because listings can come back.
