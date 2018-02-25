#  **Requirements**

## Glossary 

**User:** A person who can interact with the website in any shape or form.

**Freelancer:** A person who does work or provides services without being tied to an employer.

**Client:** A person or organization using the services of a professional person or company.

**Guest:** An outsider who has not yet registered to the applicaation, with limited accessibility.

**Job:** A non-specific task that clients offer which can be completed by a freelancer who has provided the highest bid.

**Deadline:** The final date before a job can be bid on. Alternatively, the final date before a job has to be finished. 

**Bidding:** The act of offering a price for any given task.

**Rating:** A star based system that describes how satisfied freelancers were with their clients, and vice versa.,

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

**1.2 Users (who signed up)**
 * 1.2.1. Freelancers
   * 1.2.1.1. Jobs
     * 1.2.1.2.1. Freelancers shall set a preference to see the type of the job that they desire most.
     * 1.2.1.2.2. Freelancers shall see the projects page and detailed description.
     * 1.2.1.2.3. Freelancers shall be able to apply(bid) on a project.
     * 1.2.1.2.4. Freelancers shall be able to take charge of a project for the discussed price.
     * 1.2.1.2.5. Freelancers shall be able to drop(sign off) a project.

   * 1.2.1.2. Communication
     * 1.2.1.3.1. Freelancers and clients shall be able to communicate with each other during the job and after the job is done.

   * 1.2.1.3. Rating and Comments After the Project
     * 1.2.1.4.1. Freelancers shall be able to leave a rating and comment about their client, based on their behaviour.
     * 1.2.1.4.2. The search mechanism shall prioritise freelancers that have received better overall ratings.

 * 1.2.2. Clients  
   * 1.2.2.1. Jobs 

     * 1.2.2.1.1. Clients shall be able to request a job from a specific freelancer.
     * 1.2.2.1.2. Clients shall be able to search available content if they are looking for something specific.
     * 1.2.2.1.3. Clients shall be able to select if their job is visible to other clients.
     * 1.2.2.1.4. Clients shall be able to cancel a job when there are no freelancers that have taken the job.
     * 1.2.2.1.5. Clients shall be able to change the description of a job during bidding.


### 2. System Requirements
#### 2.1. Recommendation Mechanism
  * 2.1.1. There shall be a recommendation mechanism that offers freelancers to clients according to their past job requests. 

#### 2.2. Messaging Mechanism
* 2.2.1. There shall be a messaging mechanism to maintain the communication between freelancers and clients during processes such as payment, asking questions about the status of project.

#### 2.3. Complaint Mechanism
* 2.3.1. There shall be a system to prevent inappropriate use, such as a flagging mechanism.
* 2.3.2. There shall be a system for reporting complaints with a check box with possible complaints and an "other" box.

#### 2.4. Bidding Mechanism
* 2.4.1. There shall be a deadline for bidding.
* 2.4.2. Other bids shall be invisible to bidders.
* 2.4.3. The system shall provide a notification mechanism for both parties about a change in the project status.
* 2.4.4. The winning bidder shall receive a confirmation on whether they still agree to do the job if the description has been modified.

#### 2.5. Search Mechanism
* 2.5.1. Users shall be able to search semantically with the help of user-defined tags.
* 2.5.2. Users shall be able to advanced search in terms of creator, date, category, budget. 

## Non-functional Requirements
* Security
    *  Users shall register with valid information.
    *  The system shall support the "Secure Hyper Text Transfer Protocol".
    *  The database that archives user passwords shall be hashed and crypted.
    *  Five consecutive unsuccessful log-on attempts shall result in a block.
    *  Users shall be forced to have a complex password that is least 8 characters long.
    *  The system shall have 3D-Secure Payment for payment processes.
    *  The system shall have a CAPTCHA mechanism to be protected against DDOS attacks.
    *  The system backups shall be stored in different places.
    *  The product shall notify customers of changes to its information policy. 

* Reliability
    *  The system shall have an uptime of at least 95%.
    *  In case of a downtime, the system shall recover in under 48 hours.
    *  Data shall be backed up regularly to minimize loss of information.

* Performance
    *  The system shall respond to requests within 5 seconds to avoid interruptions.
    *  The system should be able to handle at most 250 active users at any time.
    *  The system shall be able to process 70 payment transactions per second
* Usability
    *  Language of the web site shall be English and Turkish.
    *  The sign up process shall be easy and not complicated.
* Supportability
    *  The system shall support all modern web browsers.
    *  The system's application shall work on both Android and iOS.

* Availability
    *  The system shall meet or exceed 99.99% uptime.
    *  Less than 20 seconds shall be needed to restart the system after a failure.
    *  The system shall be able to support chrome browser 60, firefox browser 57("quantum") and upper versions.