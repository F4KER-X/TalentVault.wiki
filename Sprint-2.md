# User Stories and Point Allocation


**User Story #5 Browsing for available postings**
* 5 STORY POINTS: From experience, we know the front-end design of the page and connecting to the database to get jobs will not take long. What will take long is the implementation of the filter feature (spoken about at the end of this document). We think this will take long as we have never created something like this before, and are unsure how to enable filtering by job title.

**User Story #6 Adding and managing postings to the system by the Employers**
* 2 STORY POINTS: this is just post/get requests from the form onto the job posting page. We are familiar with this process so it will not take long.

**User Story #7 Candidates can apply to Employers' job postings and get informed by the system in case the Employer selects them for an interview**
* 8 STORY POINTS: applying to the employers job will not take much time, but getting informed by the employer will require more time and manpower as we are not sure how to do this.

**User Story #8 Creating and Managing Student Profile**
* 4 STORY POINTS: This wont take much time as it is just forms and database work. We are familiar with this process thanks to experience in other projects.



# Risks and countermeasures related to the 2 user stories for sprint 2

## **User Story #8 Creating and Managing Student Profile**
**Risk and Probability**: Due to the lack of experience and time, it will be difficult to ensure that all notifications sent will be secure and free of viruses. For instance, these notifications won't be filtered as spam and the user can potentially be exposed to data theft or other security risks. The probability of this is low but can increase if more users create accounts.


**Impact**: Users can get their account information stolen if exposed to a harmful notification. This could lead to problems with the law and/or the website being taken down. Thus, the impact is very high.

**Countermeasure**: Since there isn't much of a chance for this attack, we can implement a limit of notifications that can be sent at a certain time. This will minimize spam messages being sent.

***

**Risk and Probability**: The user may miss out on notifications due to technical difficulties. For example, the system can crash and notifications can be delayed. This may make the user miss out on job opportunities. The probability is high because technical issues always happen.


**Impact**: If this risk occurs, the user can miss out on job opportunities. The company can also miss out on hiring a good employer. The impact is low because it is not dangerous. If a notification is delayed the employer may get it anyways. Also, if the recruiter gets no response because the notification is never sent, they can always send another one.


**Countermeasure**: To avoid conflicts between recruiters and employers, if the website is in high capacity the user will be notified that delays might happen. Also, if the employer sends a message and it doesn’t go through within 5 minutes, an error message will be displayed stating that the “message exceeded the minimum sending time”. This will let employers know of the risk and they can decide whether they want to send another one.

















***

3 additional features to propose to TA

Filter feature --filter job postings by if they are remote or not and by length of position (full time, part time, contract)

Dashboard -- will provide the employer stats about how many people applied to each posting, how many postings they have

forgot password feature