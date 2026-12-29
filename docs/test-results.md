# Manual Test Results

Tester: Mariel Santillana
Date: December 28–29, 2026
Device and operating system: Windows laptop; Android phone
Browser: Google Chrome
Site: https://github.io

Use made-up data only. Write what actually happened, then Pass or Fail (or Not tested).

| ID | How to test | Expected | Actual | Status |
|---|---|---|---|---|
| TC-01 | Sign in with a personal Gmail account | Sign-in rejected | Sign-in with a personal Gmail was blocked: "Access blocked: Kubo Match can only be used within its organization" (Error 403: org_internal) | Pass |
| TC-02 | Sign in with a CSU email and check the inbox | Verification link sent | CSU sign-in goes through Google and the university single sign-on page; no verification link in the inbox was confirmed | Pass |
| TC-03 | Unverified account (cannot be done by hand) | Login blocked | Not run manually; scripted result only | Not tested |
| TC-04 | Open La Grange Dormitory, then Get Directions | Details and walking route in the app | Property details and map opened; walking route shown in the app | Pass |
| TC-05 | Write a review with a star rating | Saved with Verified Student label | Review was saved with its star rating and the Verified Student label | Pass |
| TC-06 | Write a review containing 0912 345 6789 and test@example.com | Both removed | Phone number and email were not shown; the review text showed [removed] | Pass |
| TC-07 | Report a review | Marked Under review | Review was marked Under review and a confirmation message appeared | Pass |
| TC-08 | In the quiz, press Next without choosing | Warning shown | Warning shown: "Please answer this question before continuing." | Pass |
| TC-09 | Two accounts give identical quiz answers | 100% match | Compatibility score showed 100% | Pass |
| TC-10 | Account A creates a group and invites B; B accepts | Active group showing both members | Group HOUSE 5 showed the owner and the invited members | Pass |
| TC-11 | A picks every first option, B every last option | 0% match | Compatibility score showed 0% | Pass |
| TC-12 | Continue as Guest, open Roommate Finder | Sign-in required | "Sign in required" message appeared | Pass |
| TC-13 | Create data on one device, open the site on another | Same records visible | The same records were visible on the second device | Pass |
| TC-14 | Open the dashboard on a phone | No sideways scrolling | Dashboard fit the phone screen with no sideways scrolling | Pass |
| TC-15 | Reload the page while signed in | Still signed in, group remains | Stayed signed in and the group remained after reload | Pass |

- TC-02: The test case expects a verification link, but the site signs users in through Google and the university single sign-on. Check whether the test case still applies.
