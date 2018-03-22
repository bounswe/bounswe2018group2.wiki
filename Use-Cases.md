# Use Case \#1: Signing Up

**Actor(s):** Unregistered Users

**Preconditions:** A user without an account visits the website.

**Description:** If a user is not registered, they have very limited access to the site, only being able to view jobs without any further action allowed. This use case allows the user to obtain privileges.

**Steps:**
   * User will enter the website.
   * User will fill in the information fields provided in the main page, then click the "Sign Up" button.
   * User will then be directed to the designated Sign Up page, where they will fill additional information.
   * User will choose if they want to open a Freelancer or Client account.
   * The system will check if the user's entered information is valid, and will send a confirmation e-mail accordingly.
   * User will click on the confirmation link inside the e-mail.
   * User will successfully be registered.

**Postconditions:**
   * The user will now have an account, with privileges depending on the type they chose.
   * They will now have the ability to log in.

# Use Case \#2: Posting a Job

**Actor(s):** Client Users

**Preconditions:** The user must be logged in on a Client account.

**Description:** Client accounts possess the ability to post new jobs on the website.

**Steps:**
   * User will enter the website.
   * User will log in if they aren't logged in from a previous session already.
   * User will press the "Start a Project" button on their profile page.
   * User will fill in the necessary information, including the job name, job description, and the payment method. 
   * User will add tags that are related to the job, to ensure it's noticed within the system.
   * User will go through with the payment.

**Postconditions:**
   * The user will now have created a job that is listed within the site.

# Use Case \#3: Searching for a Job

**Actor(s):** Users

**Preconditions:** The user must be on the website.

**Description:** Users are able to search for jobs according to keywords and tags they've decided on.

**Steps:**
   * User will enter the website.
   * User will log in if they aren't logged in from a previous session already.
   * User will be directed to the main page, where the search bar is located.
   * User will type their desired keywords in the search bar, or alternatively, they will press "Advanced Search".
   * If the user has pressed "Advanced Search", they will filter jobs based on tags, dates, and payment.
   * User will press the "Search" button.

**Postconditions:**
   * The user will have access to jobs that are filtered to their liking.

# Use Case \#4: Bidding on a Job

**Actor(s):** Freelancer Users

**Preconditions:** The user must be logged in on a Freelancer account.

**Description:** Freelancer accounts are able to bid on jobs they're interested in.

**Steps:**
   * User will enter the website.
   * User will log in if they aren't logged in from a previous session already.
   * User will click on a job they find, either via the main page, the search function or a direct link.
   * User will press the "Bid" button located on the job description page.
   * User will enter the amount they want to bid on the job, and press "Accept".

**Postconditions:**
   * The user will have bid on a job by a specific amount, qualifying them to be selected by the client.

# Use Case \#5: Messaging a user

**Actor(s):** Users

**Preconditions:** The user must be on the website.

**Description:** Users are able to communicate with each other via instant messaging.

**Steps:**
   * User will enter the website.
   * User will log in if they aren't logged in from a previous session already.
   * User will either click on the "Send Message" button located in the profile of the desired recipent, or press the "Send Message" button located in the job description, if both sides partake in the same job.
   * User will type the message they wish to deliver.
   * User will send the message, which will be put into the recipent's inbox, where they can read it anytime. They will also be sent a notification.

**Postconditions:**
   * The user will have sent a message to the person they wish to communicate with.

# Use Case \#6: Reporting a user

**Actor(s):** Users

**Preconditions:** The user must be on the website.

**Description:** Users are able to report other users for misdemeanor.

**Steps:**
   * User will enter the website.
   * User will log in if they aren't logged in from a previous session already.
   * User will click on the "Report User" button located on the other side's profile page.
   * User will select a reason for the report (Or choose "Other") , along with a short explanation, which is obligatory to fill if "Other" was chosen.
   * User will send the report which will be checked by the admins on the site.

**Postconditions:**
   * The user will have reported someone who has broken the rules of the site.

# Use Case \#7: Rating a user

**Actor(s):** Users

**Preconditions:** The user must have finished a job transaction.

**Description:** Users are able to rate the other side after a job is finished.

**Steps:**
   * User will enter the website.
   * User will log in if they aren't logged in from a previous session already.
   * User will click on the job that was recently completed.
   * User will give a rating for the other side, based on various factors.
   * User will provide comments if they wish to do so.
   * User will press the "Rate User" button.

**Postconditions:**
   * The user will have rated the person or company they have recently worked with.

# Use Case \#8: Forcefully deleting a user from the database

**Actor(s):** Admin Users

**Preconditions:** The user must have admin privileges on the website. The account to delete has numerous reports under its name.

**Description:** Admin users are able to remove misbehaving accounts from the website if necessary.

**Steps:**
   * User will enter the website.
   * User will log in if they aren't logged in from a previous session already.
   * User will either click on the Admin Panel to see which accounts have recently received valid reports, or directly enter the profile of the account they wish to delete.
   * User will click on the profile of the account that was reported multiple times.
   * User will press the "Edit Profile" button located in the account, visible only to the account owner and admins.
   * User will press the "Delete Account" button.
   * User will confirm their action after multiple confirmations.

**Postconditions:**
   * The admin user will have removed a user from the website.