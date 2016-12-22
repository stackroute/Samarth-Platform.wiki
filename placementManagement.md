## Placement Management (Posting, Update, Close) for Job Providers by Coordinators

### Posting 
- Posting : posting new job to the samarth on behalf of job provider by coordinator 

#### Views of Posting
- Job post view : this view will be an input form for posting new job. Will contains input fields for the required details for posting a job and a submitting button for post the job. Will show a message of success or error below the submit button.
- There should be two portfolios for the job Profile card.
..* one is for job card with some essential details - job role, location, skills required, experience, employer name.
..* another one is for job card with all the details.
#### Wireframe for Posting a job - (this wireframe contains the details required. This needs to be changed. Will design the new view and upload it once done.)
- ![Wireframe for posting Job](https://github.com/stackroute/Samarth-Coordinator/wiki/postJob.jpg)

#### Roles using the Posting
- Coordinator, officer : Coordinator can post new job on behalf of job provider.

### Update
- Update : Update the job details which are already posted either by coordinator or job provider.

#### Views of Update 
- Job update : this view will be an input form with filled details for the job needs to update/modify. Will contains an update button for update the job job details with new data. We can use the update view as same view used for post the job. we need to fill the details required, corresponding to which job needs to be updated. The same view can be used to display the job details, and when click on update the field should be enabled.

#### Roles using the Update
- Coordinator, officer : Coordinator can update/modify a job on behalf of job provider.

### Close job
- Close job : The posted job needs to be closed after the requirement completes or fills. 

#### Views of Close
- posted job list : List of jobs which are not closed, with a single or multiple selected close action.
- view post job details : the view for job whole details which have a close option .

#### Roles using the Close
- Coordinator, officer : Coordinator can able to close one job which is posted on samarth
- Automatic : When the interview date expires, the job should be closed automatically.

### JSON structure for Job placement
- {
    "Jobs": [{
        "id": "id",
        "EmployerDetails": {
            "EmployerName": "nameOfEmployer",
            "EmployerDescription": "Description about employer",
            "ContactDetails": [{
                "ContactPersonName": "Name of person to be contact",
                "ContactNumber": "phone number",
                "Email": "email"
            }]
        },
        "JobDetails": {
            "JobRole": "role or position of job",
            "JobDescription": "Description about job",
            "Location": "location of job",
            "SkillsRequired": [{
                "SkillName": "name of skill required"
            }],
            "InterviewLastDate": "date for interview",
            "NoOfVacancies": "number of vacancies",
            "ExperienceRequired": "experience required",
            "EligibilityCriteria": {
                "EducationDetails": [{
                    "CourseName": "Course name",
                    "yearOfPassing": "year of passing",
                    "minimumPercentage": "minimum percentage"
                }],
                "CertificationRequired": [{
                    "CertificationName": "name of certification required"
                }]
            },
            "SalaryOffered": "offered salary",
            "AnyOtherInformation": "other details - text"
        },
        "jobPostDate":"date when the job is posted",
        "lastUpdateDate":"last updated date",
        "jobStatus":"status of job - (open, closed)"
    }]
}

