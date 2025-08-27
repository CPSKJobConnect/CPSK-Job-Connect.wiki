## Functional Requirements

- Users can view a list of available job postings.  
- A job posting has an optional start date (publish date) and closing date (application deadline).  
- Users cannot apply before the publish date or after the closing date.  
- An authenticated user (student or alumni) can create and update their own profile, including uploading documents (resume, transcript, portfolio).  
- Recruiters must be verified by an admin before they can create job postings.  
- Only authorized recruiters can create, edit, or close their own job postings.  
- Job applications and profiles are stored securely in a database.  
- After a job posting’s deadline, it is visible but no longer accepts applications.  
- Students and alumni can log in and log out.  
- Only authenticated users can apply for a job.  
- An applicant can view the status of their applications (e.g., submitted, under review, accepted, rejected).  
- Admins can approve/reject recruiter accounts and remove inappropriate job postings.  

### Navigation
- If a user tries to access a job posting that is unpublished, they will be redirected to the job listings page.  
- From any page, the user can return to the job listings or their own profile dashboard.  
- The job listings page allows direct navigation to job details and application submission.  

---

## Non-Functional Requirements

- Sensitive configuration data must be kept separate from code.  
- The system should ensure data security and protect user privacy.  
- The platform should be optimized for responsive use (desktop and mobile).  
- The database should be scalable to handle a growing number of job postings and users.  
- The system should provide fast page loading and efficient queries.