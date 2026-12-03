# Defect Management Practice

I looked through the booking app code (`airbnb-clone-ts/src/pages/AddBooking.tsx`, `BookingContext.tsx`, `Bookings.tsx`) and compared it to the requirements. The booking page is at `/bookings/add`.

## Step 1: Classify the Findings

| Finding | Classification | Explanation |
| ------- | -------------- | ----------- |
| 1. No maximum on guests. The guest box only has `min="1"`, so I can type 50 guests and it still books. | Product defect | The requirement says 1–12 guests. The app never checks for more than 12, so it should show an error and it doesn't. |
| 2. There is no checkout date and no number of nights. The form only has one "Date" field. | Product defect | The requirements say a stay is 1–31 nights and check-in has to be before checkout. With only one date, the app can't check either rule. This looks like a missing feature, not a typo. |
| 3. No availability check. Booking the same rental on the same date twice works fine. | Product defect | The requirement says all requested nights must be available. `addBooking` just adds to the list and never looks at old bookings. |
| 4. No $50 cleaning fee anywhere. The bookings page only shows rental, date and guests. | Product defect | A valid reservation should include a one-time $50 cleaning fee. There is no price or total in the code at all. |
| 5. The rental dropdown looks like it has a rental picked, but the saved value is empty (`""`). If you don't touch the dropdown, the booking is saved with a blank rental. | Product defect | The state starts as `rental: ""` and the page never sets it to the first rental. The user sees one thing and the app saves another. |
| 6. Guests of 0, negative numbers or an empty box can still be typed in, and no error message shows up. Also the value is saved as text, not a number. | Product defect | The requirement says invalid info must produce an error. The browser `min` only works as a hint in some cases, and there is no code that checks it or shows a message. |
| 7. The bookings list is empty after a page refresh. | Needs more investigation | Bookings are only kept in React state, so a refresh clears them. I don't know if the team wants them saved (db.json / json-server is in the project). I would ask the product owner before calling it a defect. |
| 8. `BookingForm.tsx` is a copy of the form in `AddBooking.tsx` and isn't used anywhere. | Needs more investigation | It doesn't break any requirement, but the duplicate code could cause fixes to be made in the wrong file. Worth asking the devs about it. |
| 9. If a tester expected to type a guest count like "12.5" and see it rejected, that test is a bit off. | Problem with the test | The requirements don't talk about decimals, so the test case should be fixed or clarified first. |
| 10. Someone asks for the cleaning fee to be $75 or for a "pets" field. | Requested change | This is new or different from the requirements, so it goes through change control and not the defect list. |

Findings 1–6 are the real product defects. Findings 9 and 10 are examples I added to show the other categories. They aren't bugs found in the code.

## Step 2: Defect Report

I picked the guest limit bug.

| Field | Information |
| ----- | ----------- |
| Defect ID | DEF-001 |
| Title | Booking accepts more than 12 guests and shows no error |
| Date Reported | 2026-12-02 |
| Reporter | N. Davis |
| Application or Feature | North Vacation Booking, Add Booking page (`/bookings/add`), "Number of Guests" field |
| Test Environment | macOS, Google Chrome (latest), app run locally with `npm install` then `npm run dev` (Vite, default `http://localhost:5173`), build version 0.1.0 |
| Preconditions | App is running. The rental list loads from the json-server data (`db.json`). The bookings list is empty. |
| Steps to Reproduce | 1. Open a terminal in the `airbnb-clone-ts` folder and run `npm run dev`. <br>2. Open `http://localhost:5173/bookings/add` in Chrome. <br>3. In the "Rental" dropdown, pick "Cozy Cabin". <br>4. In "Date", pick any future date, like 12/20/2026. <br>5. In "Number of Guests", delete the 1 and type `13`. <br>6. Click "Confirm Booking". <br>7. Go to the bookings page and look at the list. <br>8. Repeat with `50` guests. |
| Expected Result | The app should block the booking and show an error that says guests must be between 1 and 12. No booking should be saved. |
| Actual Result | No error shows up. The booking is saved with 13 guests (and also with 50). It appears on the bookings page as "Rental: Cozy Cabin Date: 2026-12-20 Guests: 13". |
| Severity | Medium |
| Priority | High |
| Status | New (Open) |
| Related Requirement or Test Case | Requirement: "A reservation may include 1–12 guests." and "Invalid information must produce an error." Suggested test case: TC-GUEST-01 (boundary test for 0, 1, 12, 13 guests). |
| Supporting Evidence | Screenshot of the form with 13 guests typed in. Screenshot of the bookings page showing the 13-guest booking. Short screen recording of steps 3–7. Browser console screenshot showing no errors. Copy of the commit hash being tested. |

### Defect status tracking (how it would move)

| Step | Status | Notes |
| ---- | ------ | ----- |
| 1 | New | Reported by tester. |
| 2 | Assigned | Triage team agrees it's a product defect and gives it to a developer. |
| 3 | In Progress | Dev adds a check for 1–12 guests plus an error message. |
| 4 | Fixed / Ready for Retest | Dev merges the fix. |
| 5 | Retest | Tester tries 0, 1, 12, 13 and 50 guests. 13 and 50 must show an error. 1 and 12 must work. |
| 6 | Closed | Closed if the retest passes. If it fails, it is Reopened and goes back to the dev. |

## Step 3: Severity and Priority

| Defect | Severity | Priority | Explanation |
| ------ | -------- | -------- | ----------- |
| 1. No max of 12 guests (DEF-001) | Medium | High | The page still works, but it lets in bookings that break a rule. Users can't easily work around it because the app never stops them, but one bad booking doesn't crash anything. It should be fixed before the next release since it's a clear requirement. |
| 2. No checkout date or nights check | High | High | Booking a stay is the main feature, and without dates the 1–31 night rule and check-in before checkout rule can't work at all. Needs to be fixed before release. |
| 3. No availability check | High | Urgent | Double bookings can happen, which would cause real problems for customers and hosts. It is a major feature problem, so I'd fix it right away. |
| 4. No $50 cleaning fee | High | High | Every booking is missing money it should charge, so the main feature is wrong. It doesn't stop people from booking, so it's not Urgent, but it needs to be done before release. |
| 5. Rental saved as blank | High | Urgent | The user sees a rental picked but the booking saves with no rental, so the booking is basically useless. It's easy to hit because you just don't touch the dropdown. |
| 6. Bad guest values (0, negative, empty) with no error | Medium | Medium | The page works, but invalid data gets saved with no message. It's the same kind of issue as DEF-001, so it can be fixed together with it, and it's a little less likely to happen on purpose. |

Severity is how bad the problem is for the app. Priority is how soon it should be fixed. For example, the missing cleaning fee is a high severity problem, but a blank rental is more urgent because it happens to almost everyone.

## Root Causes and Process Improvements

**Possible causes**
- The form was copied from a simple demo (one date, one guest box) and never updated for the real requirements.
- Nobody wrote validation code, so the only check is the HTML `min="1"`.
- There is no backend, so bookings aren't checked against old ones.
- The requirements were probably not turned into test cases early on.

**Ideas to improve the process**
- Turn each requirement into at least one test case, including boundary tests (0, 1, 12, 13 guests, 1 and 31 and 32 nights).
- Add a requirements checklist to code reviews.
- Add automated tests (the form already has `data-cy="booking-form"`, so Cypress would work).
- Remove the duplicate `BookingForm.tsx` so there is only one form to maintain.
- Keep a shared defect list with IDs, status, and who owns each item.

## AI Transparency

I used AI to help look through the code and organize this file, then wrote it up in my own words.
