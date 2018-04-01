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
| 4 | User clicks on the "Submit" button after filling all the information | The information is checked for validity. If it's valid, a confirmation e-mail is sent. Otherwise, the page refreshes with the incorrect fields highlighted | - | - |
| 5 | User clicks on the confirmation link in the sent e-mail | The user is saved in the DB. | - | - |
| 6 | Check post condition | - | - | - |

**Postconditions**
* The user will have successfully obtained an account on the website.

### Acceptance Test 2: Posting a Job
**Executed By** Client User

**Short Description** Test the job creation system of the website.

**Preconditions:** 
* The user has a client account.
* User is in their profile page.

| Step  | Action |  Expected System Response | Pass/Fail | Comment |
| ------------- | ------------- | -------------| -------------| -------------|
| 1 | User presses the "Start a Project" button | A new window pop-up loads, that requires the client to input information | - | - |
| 2 | User fills in the necessary fields | The "Payment Method" becomes available | - | - |
| 3 | User chooses the "Payment Method" option | The system loads different payment methods, and the pre-saved credit card number if the user already has one | - | - |
| 4a | The user chooses a payment method and has a credit card | The "Pay" button becomes usable | - | - |
| 4b | The user chooses a payment method and does NOT have a credit card | Fields for the credit card information become available, the "Pay" button becomes usable after the fields are filled. | - | - |
| 5 | User optionally adds tags that are relevant to the job | The job is updated to match certain tags in the search system | - | - |
| 6 | The "Pay" button is processed | The payment is processed, and the job is added to the DB alongside the website | - | - |
| 7 | Check post condition | - | - | - |

**Postconditions**
* The user will have created a new job that is viewable within the system.

### Acceptance Test 3: Searching for a Job
**Executed By** Registered User

**Short Description** Test the job searching algorithm of the website.

**Preconditions:** 
* The user is logged in.
* User is in the main page.

| Step  | Action |  Expected System Response | Pass/Fail | Comment |
| ------------- | ------------- | -------------| -------------| -------------|
| 1a | User types their keywords in the "Search" field | The website returns results based on the keywords listed in the search | - | - |
| 1b | User presses the "Advanced Search" button | The Advanced Search page is loaded | - | - |
| 2b | User chooses options as necessary, including price range and rating | The "Search" button becomes usable | - | - |
| 3b | User adds tags they wish to search from | Tags are gathered from the DB, and added if they exist | - | - |
| 4 | The user presses the "Search" button | The system uses the filters to find the optimal jobs, and present them to the user | - | - |
| 5 | Check post condition | - | - | - |

**Postconditions**
* The user will have searched jobs according to their liking.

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
| 3 | User clicks on the submit button or presses Enter | The newly created bid is added to bids list in job detail page with a waiting icon. After the bid is saved on the db; the waiting icon disappears | - | - |
| 4 | Check post condition | - | - | - |

**Postconditions**
* The user will have a bid on a job by a specific amount and currency.

### Acceptance Test 5: Messaging a user
**Executed By** Registered Users

**Short Description** Users are able to communicate with each other via instant messaging.  

**Preconditions:** 
* The user must be logged in to the website.
* a. The user must be in the profile of the desired message recipent 
 b. The user must be in the job description page.

| Step  | Action |  Expected System Response | Pass/Fail | Comment |
| ------------- | ------------- | -------------| -------------| -------------|
| 1 | User clicks on the "Send Message" button | A pop-up for writing the message shows up | - | - |
| 2 | User types the message they wish to deliver. | Submit button gets activated | - | - |
| 3 | User clicks on the submit button or presses Enter | Message shows up in the recipent's inbox and receiver gets a notification | - | - |
| 4 | Check post condition | - | - | - |

**Postconditions**
* The user will have sent a message to the person they wish to communicate with.

### Acceptance Test 7: Rating a user
**Executed By** Registered Users

**Short Description** Test the rating the other side after a job is finished.  

**Preconditions:** 
* The user must not have an account on the website.
* User is on the landing page.
* The user must be logged into the system.

| Step  | Action |  Expected System Response | Pass/Fail | Comment |
| ------------- | ------------- | -------------| -------------| -------------|
| 1 | The user clicks on the job that was recently completed | The job page is loaded  | - | - |
| 2 | User presses the "Rate User" button | The rating page is loaded, Rating-form appears| - | - |
| 3 | The user fills the rating-form    | The submit field of the rating-form is activated | - | - |
| 4 | The user clicks on the "Submit" button after filling all the information| The form is checked for necessary information. If It's valid.The confirmation of the rating is returned as a response. Otherwise, the page refreshes with incorrect or missing part highlighted | - | - |
| 5 | User clicks on "OK" button of the pop-up window for confirmation | The rating of the other side is saved into the DB. | - | - |
| 6 | Check post condition | - | - | - |

**Postconditions**
* The user will have successfully rated the corresponding user that is the other side of the job on the system.


### Acceptance Test 8: Banning a User
**Executed By** Admin user

**Short Description** Test the banning misbehaving accounts

**Preconditions:** 
* The user must have admin privileges on the website. 
* The account to delete has numerous reports under its name.

| Step  | Action |  Expected System Response | Pass/Fail | Comment |
| ------------- | ------------- | -------------| -------------| -------------|
| 1 | Admin user fills in the sign up fields in the main page | The sign up button becomes usable | - | - |
| 2 | Admin user clicks on the Admin Panel | Admin Panel displays the accounts that are received invalid reports | - | - |
| 3 | Admin user clicks on the profile of the reported account | The profile page loads and admin displays the details of the profile on the page | - | - |
| 4 | Admin user presses the "Edit Profile" button | The button is visible only to the account owner and admins. | - | - |
| 5 | Admin user presses the "Delete Account" button | The delete button becomes usable and the account is deleted from the database | - | - |

**Postconditions**
* The admin user will have removed a user from the website.
