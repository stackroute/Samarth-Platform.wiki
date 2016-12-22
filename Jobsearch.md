### Functionalities Job Search
- It will contain an input filed which we can type what ever jobs we want.
- We can use the filter also for fast search
- Saving can be done by the save icon in the job profile by user or coordinates,we can view also in dropdown.
- Pagination will be there 





### Views of Job Search
- View 1: It will be in right side of the homepage and down of home page the single text input field be there we can type what ever job we want.in that right side of the search,if we hover that icon it will show the dropdown of categories which we want to select 
- View 2: If we select that categories it will display a dialog or form.(according to categories).
- View 3: The same drop down can be in single toolbar so that we can select from there also.
- View 4: In the center of the job search it will be consist of all the categories like by Location,Companies,Categories,Skills,Designation.




### Roles using the Follow-ups & Communication
-  Placement Coordinator can search for the job and Candidates are also can do the same 

- Images:[https://samarth-stackroute.slack.com/messages/wave-9/](https://samarth-stackroute.slack.com/messages/wave-9/)

### JSON STRUCTURE:
{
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
        "jobStatus":"status of job - (open, closed)"
    }]
}



