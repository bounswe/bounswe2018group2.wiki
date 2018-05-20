=====To Be Continued=====>

# Requirements

## Glossary 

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

## Functional Requirements
### 1. User Requirements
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

# Mockups

[Mockups for our project can be found here.](https://github.com/bounswe/bounswe2018group2/wiki/Web-Mockups)

[We also have mockups for mobile devices!](https://github.com/bounswe/bounswe2018group2/wiki/Mobile-mockups)

# Coding Work of the Team
## Tweety App

| Member | Work Field | Work Accomplished |
| ------ | ---------- | ----------------- |
| Ali Torğutalp  | Back-end | ? |
| Bartu İnce     | Back-end | ? |
| Ergün Erdoğmuş | Both | ? |
| Fatih Mehmet Kiriş | Front-end | ? |
| Harun Eren | Front-end | ? |
| Huriye Özdemir | Front-end | ? |
| Nilsu Pamuk | Back-end | ? |
| Şükrü Can Gültop | Front-end | ? |
| Zeki Tel | Front-end | ? |
| Everyone | Testing | Code pulling and reviewing |