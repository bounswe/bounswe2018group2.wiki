**Note: If this doesn't need its own page, merge it with Use Cases later.**

### Acceptance Test 1: Signing Up
**Executed By** Unregistered User

**Short Description** Test the sign up system of the site

**Preconditions:** 
* The user must not have an account for the website.
* User is on the landing page.

| Step  | Action |  Expected System Response | Pass/Fail | Comment |
| ------------- | ------------- | -------------| -------------| -------------|
| 1 | User fills in the sign up fields in the main page | The "Sign Up" button becomes usable | - | - |
| 2 | User presses the "Sign Up" button | The full sign up page is loaded | - | - |
| 3a | The user chooses to open a Freelancer Account | The CV submission field is activated | - | - |
| 3b | The user chooses to open a Client Account | The CV submission field is removed if it was activated | - | - |
| 4 | User clicks on the "Submit" button after filling all the information | The information is checked for validity. If it's valid, a confirmation e-mail is sent. Otherwise, the page refreshes with the incorrect fields highlighted. | - | - |
| 5 | User clicks on the confirmation link in the sent e-mail. | The user is saved in the DB. | - | - |
| 6 | Check post condition | - | - | - |

**Postconditions**
* The user will have successfully obtained an account on the website.

### Acceptance Test 4: Bidding on a Job
**Executed By** Freelancer User

**Short Description** Test the bidding on a job feature

**Preconditions:** 
* The user must be logged in on a Freelancer account.
* User is on the job detail page

| Step  | Action |  Expected System Response | Pass/Fail | Comment |
| ------------- | ------------- | -------------| -------------| -------------|
| 1 | User will press the "Bid" button | Displays a form in a popup that takes bidding value and comment | - | - |
| 2 | Enters the numeric bid amount and currency, writes a comment | Submit button gets activated | - | - |
| 3 | User clicks on the submit button or presses enter | The newly created bid is added to bids list in job detail page with a waiting icon. After the bid is saved on the db; the waiting icon disappears | - | - |
| 4 | Check post condition | - | - | - |

**Postconditions**
* The user will have a bid on a job by a specific amount and currency.
