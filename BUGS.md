# Bugs found in the Vendure storefront and API

These bugs came from manual exploratory testing of the Vendure shop while I was building the automated suite in this repository. They are not the output of the suite. Only the bugs with a test are covered automatically; everything else here is documented from the manual review and has no automated coverage today.

The list below is the selection published in the Vendure case study on my portfolio, https://karim-selim.vercel.app. That case study records 15 bugs logged in total: 1 Critical, 4 High, 4 Medium and 6 Low. This file documents the seven it lists, with the same severities. Priority is a suggested triage order worked out from the severity and the impact of each bug, not a priority recorded anywhere else.

## Summary

| # | Bug | Severity | Priority | Automated test |
|---|-----|----------|----------|----------------|
| 1 | Login works without a password | Critical | P1 | No |
| 2 | Same email can sign up many times | High | P2 | No |
| 3 | Password of 8 spaces accepted | High | P2 | No |
| 4 | Fields documented as required can be skipped | High | P2 | No |
| 5 | Add to cart works again during the success message | Medium | P3 | No |
| 6 | Search cannot be reset | Medium | P3 | No |
| 7 | Price returned with two extra zeros | Low | P4 | No |

## 1. Login works without a password

- **What happens:** the shop API accepts a login request with no password and the login succeeds.
- **What should happen:** a login request with no password is rejected with an authentication error.
- **Severity:** Critical. Anyone who knows a customer's email address can log in without knowing the password.
- **Priority:** P1. It is the highest impact bug in the set and it sits on the authentication gate itself.
- **Automated test:** none.

## 2. Same email can sign up many times

- **What happens:** registering an email address that is already registered succeeds, so the same address can be used for several accounts.
- **What should happen:** the second registration for an existing address is refused.
- **Severity:** High. It produces duplicate customer records and makes account ownership unclear.
- **Priority:** P2. Serious for data and support, but it does not hand out access the way bug 1 does.
- **Automated test:** none.

## 3. Password of 8 spaces accepted

- **What happens:** a password made of eight spaces is accepted at signup.
- **What should happen:** a password of only whitespace is rejected as weak, the same way an empty password would be.
- **Severity:** High. The account ends up with a password that is effectively empty.
- **Priority:** P2. It weakens every account created that way, but it needs the user to choose that password.
- **Automated test:** none.

## 4. Fields documented as required can be skipped

- **What happens:** many fields the API documents as required, the password among them, can be left out of the request and it still succeeds.
- **What should happen:** the request fails validation and names the fields that are missing.
- **Severity:** High. The API accepts records that break its own contract.
- **Priority:** P2. It is the widest of the validation bugs and the one most likely to reach other clients of the API.
- **Automated test:** none.

## 5. Add to cart works again during the success message

- **What happens:** clicking the add to cart button while the success message is showing adds the product a second time.
- **What should happen:** the button is inactive while the confirmation shows, or the extra click is ignored, so one click adds one item.
- **Severity:** Medium. The cart ends up with a quantity the user did not ask for, and they can correct it.
- **Priority:** P3. It shows up in the main purchase flow, but the wrong quantity is visible and fixable by the user.
- **Automated test:** none.

## 6. Search cannot be reset

- **What happens:** once a search is applied there is no way to clear it. To see all products again you have to go back to the products page.
- **What should happen:** a clear action in the search field returns the full product list.
- **Severity:** Medium. The catalogue stays filtered until the user leaves the page.
- **Priority:** P3. It costs the user a step rather than losing data.
- **Automated test:** none.

## 7. Price returned with two extra zeros

- **What happens:** a price of 15 comes back as 1500 from the API, while the UI shows 15.00.
- **What should happen:** the API and the UI agree on the value, so a client reading the API does not show a price 100 times too high.
- **Severity:** Low. The storefront itself displays the correct amount.
- **Priority:** P4. The visible store is correct, and the wrong value only reaches other clients of the API.
- **Automated test:** none.

## Another known bug, outside this list

`registerCustomerAccount` accepts an email address with no `@` and returns success. That one is documented in the README and does have an automated test, marked `test.fail`. It is not part of the case study selection above.
