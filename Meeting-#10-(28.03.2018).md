## Meeting Overview

### Attendees
* Bartu İnce 
* Nilsu Pamuk
* Zeki Tel
* Ergün Erdoğmuş
* Ali Torğutalp
* Şükrü Can Gültop


### Time and Location
* Computer Engineering Lounge @18.00, 20.03.2018 

## Agenda items
* Discuss what is "Acceptance Testing"
* Look examples of Acceptance tests
* Create initial test cases for our platform
* Decide on tasks, assign them to people
* Decide on online meeting time (or decide on whether we should do an online meeting or not)
* Eat the best cookie in the world, in Kuzey Cafeteria

## Meeting Notes
1) We have talked about "Acceptance Testing" and decided it is about designing test cases that will test our requirements match with use cases and system design.
2) We've looked some sample test cases in [Acceptence testing template](https://images.template.net/wp-content/uploads/2015/12/29053639/Test-Case-Template-PDF.pdf)
3) We've created an acceptance testing template and filled it with a simple test
4) Talked who wants some specific use case, Zeki wanted 7
5) We've decided not to meet online for this week.
6) Next week, Şükrü Can will lead the meeting.
7) Sadly, we couldn't eat the best cookies in the world; because, some friends(..!11!) were hungry... (They went to yemekhane to eat güveç)

## Assignments
| Assignee  | Assignment |  Deadline |
| ------------- | ------------- | -------------|
| Ergün | Split acceptance testing tasks | 28.03.2018 23.00 |
| Ali | Create 8th user case's acceptance test | 30.03.2018 23.00 |
| Zeki | Create 7th user case's acceptance test | 30.03.2018 23.00 |
| Ergün | Create 6th user case's acceptance test | 30.03.2018 23.00 |
| Nilsu | Create 5th user case's acceptance test | 30.03.2018 23.00 |
| Bartu | Create 1, 2, 3, 4th user cases' acceptance test | 30.03.2018 23.00 |

## Additional Resources
### Example acceptance test and the template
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