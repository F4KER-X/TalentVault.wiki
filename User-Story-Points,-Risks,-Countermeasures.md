# User Stories and Point Allocation

**[User Story 1: Registration Page](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/3)**
* 2 STORY POINTS: The registration page does not require significant design or user experience considerations, such as complex animations or custom visual elements, which can add complexity and increase the story point value.


**[User Story 2: Login Page](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/4)**
* 2 STORY POINTS: The login page has a well-defined scope and relatively few acceptance criteria. As a result, the team can easily understand what needs to be done and how to test it.

**[User Story #5 Browsing for available postings](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/25)**
* 5 STORY POINTS: From experience, we know the front-end design of the page and connecting to the database to get jobs will not take long. What will take long is the implementation of the filter feature (spoken about at the end of this document). We think this will take long as we have never created something like this before, and are unsure how to enable filtering by job title.

**[User Story #6 Adding and managing postings to the system by the Employers](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/24)**
* 2 STORY POINTS: this is just post/get requests from the form onto the job posting page. We are familiar with this process so it will not take long.

**[User Story #7 Candidates can apply to Employers' job postings and get informed by the system in case the Employer selects them for an interview](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/23)**
* 8 STORY POINTS: applying to the employers job will not take much time, but getting informed by the employer will require more time and manpower as we are not sure how to do this.


**[User Story #8 Creating and Managing Student Profile](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/27)**
* 4 STORY POINTS: This wont take much time as it is just forms and database work. We are familiar with this process thanks to experience in other projects.

**[User Story #9 Applicants can apply to jobs and view their applications ](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/76)**
* 3 STORY POINTS: Implementing the apply functionality may take some time, but viewing the applications will be a quick process as it is simple to the view jobs functionality that we have already implemented

**[User Story 10: Applicants can Filter through Jobs](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/78)**
* 6 STORY POINTS: This will take a while because we are unsure of how to implement this and none of us have previous experience doing something similar

**[User Story 11: Applicants can view statistics about their applications](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/79)**
* 4 STORY POINTS: This will Not take that long as we are familiar enough with JS  and database work to implement functions that calculate the statistics we are looking for (how many jobs applied to total, how many accepted, how many rejected)

**[User Story 12: Report Bug Feature](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/80)**
* 2 STORY POINTS : The CSS/HTML for this page will be simple, and we are familiar with how to implement the functionality thanks to previous projects


 


# Risks and countermeasures for user stories

## **[User Story 1: Registration Page](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/3)**

**Risk:** Someone could register for an account with an email thats already in the system

**Probability:** Low, as we assume people will be registering with their own emails and will know if they have an account with us or not. This will only happen if a person forgets they have an account with us, a person makes a typo in an email address that happens to be another users email address, or a person is deliberately trying to use another persons email address to register.
 
**Impact:** This has a great impact as it will cause inconsistencies when the users try to apply to jobs. We wont know which user is actually applying (ex: one is a software engineer, the other is an accountant, what if the accountants cv is sent to a software job).

**Countermeasure:** Implement a security functionality that checks the database to see if the email has already been registered. If the email is registered, throw an error to the user to let them know.




## **[User Story 2: Login Page](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/4)**

**Risk:** The user forgets their password and is unable to login.

**Probability:** High, users forget their passwords often.

**impact:** It will be extremely frustrating for users if they are unable to log in, especially if they have received an email saying they have been selected for a job and they can no longer access this job because they dont have their password.

**countermeasure:** Perhaps provide a forgot password feature that can help users recover their accounts by resetting their passwords.




## **[User Story #5 Browsing for available postings](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/25)**
**Risk and Probability**: The user may not find the posting he is looking for. This is highly probable because we do not have filtering. Thus, the higher the number of total postings, the higher the risk.

**Impact**: This may lead to wasted time, and confusion, because the user will have to scroll many pages to find his posting. 

**Countermeasure**: First countermeasure would be to add a system of pages, based on filtering. This can be done in later sprints as the current number of total postings will remain low for now. Thus, the postings the user will be looking for will be loaded first which will greatly decrease his time loss. Second countermeasure possibly is that since the number of postings is currently low, while there is no filtering based on preference, there could be a very simple filtering based on date of creation. The postings created the most recent will be shown and loaded first, because that’s the postings users would have a greater chance of looking for.

**Risk and probability**: Due to the lack of filtering, all postings will be loaded at once. Or, they will have to be all loaded with a certain limit of pages per load. The higher the number of postings, the higher the risk.

**Impact**: There might be memory overuse or a speed problem when loading pages. This is because we do not have filtering, we will have to load all postings until the user finds his desired one. This will also look like a bad system design for the website.

**Countermeasure**: The countermeasure for the memory would be to add a limit of loaded postings per search pages. For example, on browse we will load three pages of 15 postings each. When second page is reached, the three next ones will be loaded. And only the three pages before and after the current page will remain loaded. Another countermeasure is that once reaching a certain point, the previous pages will be unloaded. This will fix the slowness as well as the bad system design because the postings total lengths will be kept at a minimum.





## **[User Story #6 Adding and managing postings to the system by the Employers](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/24)**

**Risk:** An employer can delete a job without deleting the applications associated with it. All of the candidates who applied to this job who have not been rejected or accepted will be confused as their application status will be marked pending indefinitely.

**Probability**: High. Its possible a company cancels a job as it doesnt need it anymore, or that a recruiter finds their perfect candidate. Instead of marking the job closed, they can delete it.

**impact:** Applicants will be frustrated as they will believe their jobs are pending when in reality they've been closed by the recruiters. 

**countermeasure:** Make sure that when a job is deleted, the applications are deleted as well so the applicant doesnt think that their application is pending indefinitely.



## **[User Story #7 Candidates can apply to Employers' job postings and get informed by the system in case the Employer selects them for an interview](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/23)**

**Risk**: A user may accidentally apply twice to the same posting.

**probability:** The probability is high. If the user is applying to jobs and is not keeping track of which job they are applying to , they may accidentally apply to the same job twice since this job was appealing to them the first time around. They may also be confused and think that their first application never actually went through, and will be inclined to send multiple applications.

**impact:** Applicants will be frustrated with our system and may want to stop using it as they believe none of their applications are going through.

**countermeasure:** Ensure that once a candidate applies to a job and the application goes through, that apply button is blocked so they cannot apply a second time. Perhaps we can implement a button change where once the user applies, the blue "Apply" button becomes a green "applied" button that cannot be clicked.




## **[User Story #8 Creating and Managing Student Profile](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/27)**
**Risk and Probability**: Due to the lack of experience and time, it will be difficult to ensure that all notifications sent will be secure and free of viruses. For instance, these notifications won't be filtered as spam and the user can potentially be exposed to data theft or other security risks. The probability of this is low but can increase if more users create accounts.


**Impact**: Users can get their account information stolen if exposed to a harmful notification. This could lead to problems with the law and/or the website being taken down. Thus, the impact is very high.

**Countermeasure**: Since there isn't much of a chance for this attack, we can implement a limit of notifications that can be sent at a certain time. This will minimize spam messages being sent.



**Risk and Probability**: The user may miss out on notifications due to technical difficulties. For example, the system can crash and notifications can be delayed. This may make the user miss out on job opportunities. The probability is high because technical issues always happen.


**Impact**: If this risk occurs, the user can miss out on job opportunities. The company can also miss out on hiring a good employer. The impact is low because it is not dangerous. If a notification is delayed the employer may get it anyways. Also, if the recruiter gets no response because the notification is never sent, they can always send another one.


**Countermeasure**: To avoid conflicts between recruiters and employers, if the website is in high capacity the user will be notified that delays might happen. Also, if the employer sends a message and it doesn’t go through within 5 minutes, an error message will be displayed stating that the “message exceeded the minimum sending time”. This will let employers know of the risk and they can decide whether they want to send another one.




**Risk and Probability**:  Due to the lack of budget and experience of the team, it will be difficult to find a proper robust authentication method. The higher the number of users, the higher the possibility of targeting data theft. 

**Impact**: Data breach could be a very big problem for users. They could have their email and password stolen, and it’s associated with their contact information and profile picture. This could lead to possible lawsuits and other project-ending scenarios.  

**Countermeasure**: The current countermeasure: As is, the website is too small for this kind of attack. We will be using JWT tokens for now. If the website is to grow another countermeasure will be put in place. A better authentication system such as two-factor authentication will be worked on and more time will be put into investing in a more robust platform.

**Risk and Probability**: The users may input false data. For example, impersonation of other users or adding pdf files or images that could be improper. (For example, someone uploading a book instead of their resume, or inappropriate images). Again, the greater the number of users, and the less the number of admins, the greater the chance.

**Impact**: This could ruin the reputation of our website, as well as annoy users into leaving the site, and consider it unprofessional. 

**Countermeasure**:  First countermeasure would be having admins monitoring the site. Paid admins looking for trolls to have their account deleted. Eventually, this will reduce the number of people impersonating users or falsifying their data. The second countermeasure possible would be to have an identification system in place. Each user will have to have their data validated by admins to have an official account. And the users who do not have an official account could be “limited-users”.



## **[User Story #9 Applicants can apply to jobs and view their applications ](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/76)**

**Risk**: If a person is applying to many jobs, their view application page will be cluttered with job posts. This will make it difficult to see which jobs are currently relevant to them, and which are older jobs.

**Probability:** High, usually when people are searching for jobs they apply to a high number.

**impact:** It is not a problem with functionality, but more a nuisance. It is not user friendly.

**countermeasure**: We should implement a function that removes the jobs from the view application page once the job is closed, or a functionality that allows users to delete an application (not the actual application, but the view of it in their page) when they've been rejected. That way they are not being displayed old closed jobs or jobs theyve been rejected from.

## **[User Story 10: Applicants can use search bar to search by job title](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/78)**

**Risk:** The user searches for a job title that doesnt exist.

**Probability:** High, its likely possible that  the job doesnt exist on our system, or that it exists but is called something else.

**impact:** This is a low impact risk, as this is a common occurrence on many websites with search bars.

**countermeasure:** Have a message that displays when there is no matching results, and prompt users to search for something else


## **[User Story 11: Applicants can view statistics about their applications](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/79)**

**Risk:** Applicants may be shown inaccurate statistics and/or might misinterpret the statistics they view. 

**Probability:** High. Biases behind statistics as well as lack of knowledge can easily alter the applicant’s perception of their statistical results.

**impact:** This can lead to misunderstandings if the applicants are given inaccurate statistics. Also, misuse of statistics might lead applicants to make wrong decisions about their careers, which gives rise to issues between the applicants and us.

**countermeasure:** Ensure that applicants understand the statistics given to them by providing a detailed explanation of their results as well as the means of calculating these results.


## **[User Story 12: Report Bug Feature](https://github.com/F4KER-X/TalentVault-SOEN-341-Project-2023/issues/80)**

**Risk:** Users may submit inaccurate bug reports. This refers to reports that are incomplete and provide the developers with minimal understanding of the bug.

**Probability:** High. The general public doesn’t properly understand how to describe a bug, which will lead to an inaccurate report.

**impact:** Inaccurate bug reports will result in lots of work from the website developers since they will need to spend time understanding what and where the bug is and how to fix it. This creates lots of frustration and wasted time spent.

**countermeasure:** To minimize this risk, the report bug form should be very detailed to ensure that the user lists where and when exactly the bug was found. In addition, the form should be blocked from being sent to the developers if the user left a section blank (ensuring that the report is as detailed as possible)
***

