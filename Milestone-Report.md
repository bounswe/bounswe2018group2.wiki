## Executive Summary (Summary of project status and any changes that are planned for moving forward)

Our project was about creating a freelancer platform, basically it is an online platform where employers and freelancers can be connected.

So far in this semester, we planned the project for the next semester and consistently made changes on the details of the project. We've identified our functional and non functional requirements; and after several revisions we finalized our first version. Although these requirements are adequate for our project; they may be subject to change because of the client meetings, development process and external software dependencies.

We've created initial version of mockups; and those mockups will be a guide to our design process.

We've created use cases, user stories and acceptance tests to see that our requirements will match with our features.

###  Changes that are planned
* Requirements document will always be up to date with our development process.
* Mockups will be created before each UI design. 

### List and status of deliverables
#### 1. Initial Requirements and Project Planning

  **1.1. Requirements (DONE)**

   * The requirements of the project are determined according to our project's feature that the project should include. 
 After the composition of the first version, the requirements face some changes according to the feedbacks. Also, the 
 similar projects are compared with our project and we revise the requirements. Finally, the requirements reach the final 
 version and it is completed.

  **1.2. Project Planning (DONE)**

  * By preparing the project plan, We determine the outline of the plan firstly. Then, we used the Project Libre to create 
  a High Level Project Plan. The plan includes our tasks on Cmpe 352 Course and some future planning about Cmpe 451.

#### 2. UI Design

**2.1. User Stories(DONE)**

- When we prepare User Stories, we determined a target group. That is, who is expected to use our platform. The client and freelancer stories are indicated. We prepared three User Stories.

**2.2. Web Mockups(DONE)**

- When we prepare mockups, we make advantage of the NinjaMock website.  Our web mockups includes Landing Page, Sign Up Page, Profile Page, Project Page and Submit Page. Also, we show the web mockups on a User Story that includes Job Description Page, Advanced Search page, Results page. Finally, we completed the web mockups.

**2.3. Mobile Mockups (DONE)**

- Mobile mockups are prepared in a similar way with the web mockups. We redesigned and converted  the above mentioned pages in the web mockups. Finally, we completed our mobile mockups.

#### 3. High Level Design of the System

**3.1. Class Diagram (DONE)**

- This diagram indicate that how  the class and objects in the projects are related or connected each other. That is, some class extend a higher class or may have parent-child relationship. Also,we show  how many fields the classes have and what kind of field the project include. With the class diagram, we have shown easily their relationship. Finally, we completed the class diagram and attached it to the report.

**3.2. Sequence Diagram (DONE)**

- We prepare sequence diagrams for each scenario that could be performed in our project. These are Sign Up, Search for a Job, Bidding on a job, Messaging a User, Reporting a User, Rating a User, Banning a User. In this diagram, we have shown the operations, function and system state(UI, Server side, Database operation) when a user visits and does something. Finally, we completed the sequence diagram and attached it to the report.

**3.3. Acceptance Testing (IN PROGRESS)**

- We design the acceptance test according to  Sequence diagrams. We prepared an acceptance test for each sequence diagram. However, we have not used on the project yet. We can count it in progress.

#### 4. API Implementation (DONE)

- We implemented an API which is about haunting 5 most currently popular tweets with a given topic and sharing it at your account. We used Python ,Flask Framework and Twitter API. The API source code is attached to our Github repo.

#### 5. Implementation (FUTURE)

- We have not started the implementation of the project. However, we separate it as follows and we will finish in the next semester.

**5.1. Database**

**5.2. Server side**

**5.3. Mobile**

**5.4. Web**

#### 6. Testing (FUTURE)

- After the implementation has been finished, we will begin testing in following tests

**6.1. Integration testing**

**6.2. End to end testing**

**6.3. Smoke testing**

**6.4. Security testing**
### Evaluation of the status of deliverables and its impact on plan

The deliverables which are done includes requirements, project plan, user stories, mock-ups, API, class and sequence diagrams. We think those are satisfactory before starting implementation of the project. Acceptance tests are still in progress because there is not a tangible project to really test it. And there are some delivirables, which are not yet started due to that we did not start to produce the actual project, like implementation deliverables and detailed tests.

**1. Requirements(Done)**
   - The requirements were subject to change throughout the semester and it will be in the next semesters. However, They are pretty accurate now thanks to client feed-backs and several revisions so we can count requirements  as done. The requirements are like anchor to our projects so if they were not completed, we could not continue to our project related 

**2. Project Plan(Done)**
   - Project plan should grow as we continue the project. We endeavored to keep the project plan up to date. The project plan includes our finished and future tasks. The current version is up to date and therefore done.

**3. User Stories(Done)**
   - The user stories are prepared according to possible users and target market. We designed the platform to satisfy user expectations. We believe user stories are ready and finished.

**4. Mock-ups (Done)**
   - We prepared mock-ups for web and mobile mock-ups. We can use those mock-ups while designing and implementing actual platform. We prepared several pages which will be most useful. With those pages, mock-ups are done according to plan, and they will be useful in future implementations. 

**5. Class and Sequence Diagrams(Done)**
   - High level design diagrams are done for our future implementation. Class diagrams would be used as reference while coding and sequence diagrams are work flow of the program. With their being ready, we can have general idea of how program will work. 

**6. Acceptance Testing(In progress)**
   - We design acceptance tests to use later. the tests are actually  are ready to use but there is no program to run with those conditions. When we start to implementation we can test those tests.
    
**7. API Implementation(Done)**
   - We tried to write a useful program which uses twitter API. It is done but we did not decide whether we will use it for our actual project or if we will use how can we use.  

**8. Implementation(Future)**
   - We have not started implementation yet. But we make some classifications to share jobs. We will need detailed planing to implement the platform in the next semester.
    
**9. Testings(Future)**
   - During and after implementations and changes we will need many tests, so we plan to design some tests for those purposes.

## A summary of coding work done by each team member (In tabular format)
We all contributed on one project that accomplishes one main goal which was getting popular tweets for some searches and publishing some of them in our own account (http://twitter.com/boun2018group2)

| Member | Work Field | Work Accomplished |
| ------ | ---------- | ----------------- |
| Ali Torğutalp  | Back-end | Set up back-end structure and tweepy configurations. Added code for retrieving hashtags |
| Bartu İnce     | Back-end | Added helper functions for keyword searching and tweet retrieval |
| Ergün Erdoğmuş | Both | Handled the data retrieving and action handling logic in frontend, deployed the backend to Amazon EC2 (lost 2$ 😢) |
| Fatih Mehmet Kiriş | Front-end | ? |
| Harun Eren | Front-end | ? |
| Huriye Özdemir | Front-end | Designed and visualized with HTML and CSS |
| Nilsu Pamuk | Back-end | Added helper functions for posting tweets|
| Şükrü Can Gültop | Front-end | Only pullling and testing the code and reviewing |
| Zeki Tel | Front-end | Designed and visualized with HTML and CSS |
| Everyone | Testing | Code pulling and reviewing |

## Software development infrastructure: Your API assignment (from development to deployment).
We've used Python for backend; and made use of [Flask](https://github.com/pallets/flask) micro framework for developing the Rest API and bootstrapped with a starter project. We had routes `/directmessage`, `/posttweet`, `/searchkey`, `/gettweets` and some of them were only experimentation purposes and not used in demo app.

In frontend, we've used plain old javascript and css; so there wasn't any build process involved.

For deploying things; we've used `nginx` as a proxy server that routes requests from `ip:80/api` to `:5000` which our Python server runs on. Frontend static files served as just files and there weren't any additional server running on top of them. We've handled `ip:80` requests with serving static files.
## Tools
Evaluation of tools and managing the project. This is a lessons learned from the project development decisions made so far. Tools are for planning, IDE, frameworks, and everything. The management is the process used by the team, including how the tools are being effectively utilized. If there are some aspects that are not working out, what kind of changes are planned.

__Tools__
* NinjaMock
  * NinjaMock was used for mockups by the all team members. It is easy and useful tool to handle mockups. It has different features for different devices. Therefore, mobile and web mockups easily taken care of. The only drawback of the NinjaMock is slow instant update. 
* Draw.io
  * Draw.io was used for Class & Sequence Diagrams. It is quite useful web application to draw diagrams. It has handy elements for different concepts such as UML diagrams. Also users can synchronize the work done with their cloud accounts.
* ProjectLibre
  * ProjectLibre was the main tool we've used for project planning. We were a bit prejudiced about it since it was an old software and its' UI was like 90s websites. However, it turned out to be a great tool for project planning that helps you control all aspects of the project such as milestones, developers, managers, tasks...
* Discord
  * Discord was used as a secondary source of communication, after WhatsApp. It has the ability to make calls to other people, alongside having voice channels for servers. These features were perfect for our planned weekly discussions, as not everyone had the capability to physically show up at our designated meeting places every week.
* GitHub
  * Eventhough GitHub was mandatory to use, we liked it very much. That every documentation is reachable and editable by everyone made teamwork very easy. When we were working on our practice app, being able to pull the code, and merge with the original code after we wrote our part very easyly saved us a lot of trouble.
* Sublime Text
  * Sublime Text editor was one of the tools we use for coding when developing API. It is very useful text editor with some functionalities and indispensable tool for a programmer, because it provides all the tools you need to build a program. That's why most of us preference was to use it.

__Management__
* Issues
  * Issues and their labels are one of key helpers in a group project. They provide group members to keep up with the work. They have significant role especially when it comes to coding parts. We set our issues-labeling style a bit late because meetings were sufficient to organize the work. Self-assigned issues have also been useful to share the work and self-motivation.
* Pull Request
* Meetings
* Online communication

## Requirements

### Glossary 

**User:** A person who can interact with the website in any shape or form.

**Freelancer:** A person who does work or provides services without being tied to an employer.

**Client:** A person or organization using the services of a professional person or company.

**Guest:** An outsider who has not yet registered to the application, with limited accessibility.

**Job:** A non-specific task that clients offer which can be completed by a freelancer who has provided the highest bid.

**Deadline:** The final date before a job can be bid on. Alternatively, the final date before a job has to be finished. 

**Bidding:** The act of offering a price for any given task.

**Bidder:** The person who does the bidding.

**Rating:** A star-based system that describes how satisfied freelancers were with their clients, and vice versa.,

**Flagging:** Reporting misbehaviour of a user.

**Captcha:** A computer program or system intended to distinguish human from machine input.

**3D-Secure:** A security protocol to prevent fraud in transactions with credit and debit cards online.

### Functional Requirements
#### 1. User Requirements
**1.1 Guests**
 * 1.1.1. Guests shall be able to sign-up anytime.
 * 1.1.2. Guests shall be able to visit the site's 'about page'
 * 1.1.3. Guests shall be able to see the tutorials and relative materials.
 * 1.1.4. Guests shall be able to see the projects' headline and brief descriptions.
 * 1.1.5. Guests shall be able to search for specific kinds of projects.

**1.2 Users (who signed up)**
 * 1.2.1. Freelancers
   * 1.2.1.1. Jobs
     * 1.2.1.2.1. Freelancers shall set a preference to see the type of the job that they desire most.
     * 1.2.1.2.2. Freelancers shall see the projects page and detailed description of projects.
     * 1.2.1.2.3. Freelancers shall be able to apply(bid) on a project.
     * 1.2.1.2.4. Freelancers shall be able to take charge of a project for the discussed price.
     * 1.2.1.2.5. Freelancers shall be able to drop(sign off) a project.
     * 1.2.1.2.6. Freelancers shall be able to update their profile page and password.
     * 1.2.1.2.7. Freelancers shall be able to update their skills and interests.
     

   * 1.2.1.2. Communication
     * 1.2.1.3.1. Freelancers and clients shall be able to communicate with each other.

   * 1.2.1.3. Rating and Comments After the Project
     * 1.2.1.4.1. Freelancers shall be able to leave a rating and comment about their client.
     * 1.2.1.4.2. The search mechanism shall prioritise freelancers that have received better overall ratings.

 * 1.2.2. Clients  
   * 1.2.2.1. Jobs 

     * 1.2.2.1.1. Clients shall be able to request a job from a specific freelancer.
     * 1.2.2.1.2. Clients shall be able to search available content if they are looking for something specific.
     * 1.2.2.1.3. Clients shall be able to select if their job is visible to other clients.
     * 1.2.2.1.4. Clients shall be able to cancel a job when there are no freelancers that have taken the job.
     * 1.2.2.1.5. Clients shall be able to change the description of a job during bidding.
     * 1.2.2.1.6. Clients shall be able to edit a project.
     * 1.2.2.1.7. Clients shall be able to choose a freelancer based on their bid for a project.
 * 1.2.3. All Users
   * 1.2.3.1. Users shall be able to flag inapproriate use of the site and breaching the code of conduct.

### 2. System Requirements
#### 2.1. Recommendation Mechanism
  * 2.1.1. The system shall provide a recommendation mechanism for clients that offers freelancers according to their past job requests. 
  * 2.1.2. The system shall provide a recommendation mechanism for freelancers that offers jobs according to their profile and their past searches. 

#### 2.2. Messaging Mechanism
* 2.2.1. There shall be a messaging mechanism to maintain the communication between freelancers and clients during processes.

#### 2.3. Complaint Mechanism
* 2.3.1. There shall be a flagging system to notify administrators of misbehaviour.
* 2.3.2. There shall be a system for reporting complaints with a checkbox with possible complaints and an "other" box.

#### 2.4. Bidding Mechanism
* 2.4.1. Other bids shall be invisible to bidders.
* 2.4.2. Other bids shall be invisible to guests as well.


#### 2.5. Search Mechanism
* 2.5.1. The system shall provide support for user-defined tags which allow jobs to be filtered based on their field of work.
* 2.5.2. The system shall contain an advanced search mechanism that lets the user set restraints for creator name, date, topic and budget. 

#### 2.6. Notification Mechanism
* 2.6.1. The system shall notify clients when their job has received a new bid.
* 2.6.2. The system shall notify both types of users when they receive a direct message.
* 2.6.3. The system shall notify a freelancer when one of their current jobs had its description changed by its client.
* 2.6.4. The system shall notify a freelancer when they win a bidding.

## 3. Non-functional Requirements

#### 3.1 Security
    
* 3.1.1. Users shall register with valid information.    
* 3.1.2. The system shall support the "Secure HyperText Transfer Protocol".
* 3.1.3. The database that archives user passwords shall be hashed and encrypted.        
* 3.1.4. Users shall be forced to have a complex password that is least 8 characters long.    
* 3.1.5. The system shall have 3D-Secure Payment for payment processes.    
* 3.1.6. The system shall have a CAPTCHA mechanism to be protected against DDOS attacks.    
* 3.1.7. The system backups shall be stored in different places.
* 3.1.8. The product shall notify customers of changes to its information policy. 

#### 3.2. Reliability
   
* 3.2.2. In case of a downtime, the system shall recover in under 48 hours.    
* 3.2.3. Data shall be backed up regularly to minimize loss of information.
* 3.2.4. The system shall do weekly full backups and daily differential backups.

#### 3.3. Performance

* 3.3.1. The system shall respond to requests within 5 seconds to avoid interruptions.
* 3.3.2. The system should be able to handle at least 250 online users at any time.
* 3.3.3. The system shall be able to process 70 payment transactions per second.

#### 3.4. Usability

* 3.4.1. The website shall be fully available in both English and Turkish.

#### 3.5. Availability

* 3.5.1. The system shall meet or exceed 99% uptime.
* 3.5.2. Less than 20 seconds shall be needed to restart the system after a failure.
* 3.5.3. The system shall be able to support Chrome browser version 60 and Firefox 57("quantum") and their newer versions.
* 3.5.4. The system shall have an Android application which should work at Android 6.0 and newer versions.

#### 3.6 Annotation

* 3.6.1. The W3C Web Annotation Data Model shall be used to annotate items.
* 3.6.2 The annotations shall be tested by test team to ensure that they work correctly.

#### 3.7. Flexibility

* 3.7.1. The system shall be designed in a modular manner so that new features could be introduced easily.
* 3.7.2. The system shall be designed in a readable manner so that modifications can be done easily.
* 3.7.3. The system shall be designed to add new features easily.

***

# Mockups
## Web Mockups
### Scenario 1 : Mert Çağlar Sezgin

Owing to Mert Caglar is a software developer who works remotely in a company, he devotes his spare time to himself. One day, after the work, he is sitting in a cafeteria with his friends and they are asking him why he does not make use of his spare time well and suggest him to work as a freelancer at Pickmeup. He likes this idea and he is logging in to this site from his phone right away.

* **Landing Page of the App**
1. He creates a new account as a freelancer on landing page and logs in.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/mobile_scenario/Mobile1.2%20Landing%20Page.png)

* **Home Page**
2. He starts surfing on homepage to explore the website and searches latest jobs. 

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/mobile_scenario/Mobile2.2%20Home%20Page.png)

* **Job Search**

3. To search a job for himself, he adds new tags that identifies himself such as Software and Java. Then he determines the price range for the job. 

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/mobile_scenario/Mobile%20Search.png)

* **Job Detail Page**
4. As a result of his search, he finds a job that Linkedin sees the software engineer to expand their features. He decides to visit client page to see job details because Linkedin is a super trusted client with 4.8 points. He thinks that it will be a good experience for his future.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/mobile_scenario/Mobile%20Job%20Detail.png)

* **Job Detail Page Scroll**
5. After reviewing the job details, he bids for the job to try his chance!

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/mobile_scenario/Mobile%20Job%20Detail%202.png)

## Web Mockups
### Scenario 2 : İlber Tatlıcıoğlu
As well as being a good business man, İlber is a very artistic gentleman at the same time. Together with his wife, they decide to buy tables for their newly purchased houses and to design their houses. He wants to paint and hang himself in his home, but his wife wants to get more professional tables. So when surfing to get a table on the internet they meet with Pickmeup site. They decide to register on the site to find a reliable artist.

* **Landing Page**
1. Before registering on the site he looks at the projects and gets information about the website. Then he registers by creating a new username and password.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario1/Landing%20Page.png)

* **Sign Up Page**
2. On the sign up page, he enters his address, username, email and birth date information to give details about him and marks the client option.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario1/1%20Sign%20up.png)

* **Profile Page**
3. He enters his profile page and briefly defines himself. Then he clicks on the start project button on the left side bar to find the artist he is looking for.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario1/1%20Profile%20Page.png)

* **Project Page**
4. He gives detailed information related to the painting. He sets the price and writes the relevant tags so that the artist can find it when they search. Finally he sets the due date and adds payment information.
![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario1/Copy%20of%201%20Project%20Details.png)

* **Submit Page**

5. He submits the project and starts to wait the artists.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario1/1%20submit%20page.png)


### Scenario 3 : Éléonore Deren Yıldız

Éléonore Deren dreams of traveling around the world with her boyfriend while sitting in the sea at the end of the course one day at Galatasaray University. When the school is over, she thinks she should save money enough to be able to travel the world. When thinking about how to make money, it comes to mind translating job because she knows many languages. She feels fortunate to work  on Netflix before and she feels confident about it. Then she decides to start as a freelancer at Pickmeup.


* **Landing Page**
1. Before registering on the site she looks at the projects and gets information about the website. Then she registers by creating a new username and password.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario2/Landing%20Page.png)

* **Sign Up**
2. On the sign up page, she enters her address, username, email and birth date information to give details about her and marks the freelancer option.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario2/Sign%20Up.png)

* **Profile Page**
3. She enters her profile page and briefly defines herself. Then she adds preferences and her prior job experiences.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario2/Profile%20Page.png)

* **Main Page for Freelancers**
4. She is surfing on main page to find relevant jobs for her and evaluating the jobs according to ratings. 

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario2/Main%20Page.png)

* **Advanced Search**
5. She wants to search with more detailed information about job and uses advanced search option. She adds keywords about languages, time limit and price range. She gives 4 stars to minimum client rating and also adds relevant tags.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario2/Page%201.png)

* **Search Results**
6. According to specifications that she determined on the advanced searched, she viewed search results.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario2/Copy%20of%20Main%20Page.png)

* **Job Description**

7. She sees NetFlix in search results and wants to work there again. Then she cliks to read job description and bid for the job.

![](https://raw.githubusercontent.com/bounswe/bounswe2018group2/master/images/web_scenario2/Job%20Details.png)

***