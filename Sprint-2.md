Dates: 2-12-24  --> 2-23-24


# Tasks Completed
- [x] #37 Better Project Views
- [x] #47 Update Templates
- [x] #48 ER Diagram of old job-mon-app
- [x] #49 ER Diagram for new app
- [x] #62 Set up Orthanc Configs for Client and Example Tool
- [x] #73 Acceptance Testing
- [x] #76 Additional DICOM data
- [x] #79 Configuration for pytest-cov
- [x] #80 Connect Server Logger to API
- [x] #86 Implement the Update Step Functionality
- [x] #88 Jobs need to be accessible via the Navbar
- [x] #90 Add DocStrings for Autodocs
- [x] #91 Change Name of JobMonitoringApp
- [x] #94 Sonar needs to ignore Test dirs
- [x] #99 Better error messaging on frontend
- [x] #100 Missing Requirements
- [x] #110 Failing event datetime test

# Tasks Leftover
- [ ] #63 Extend Example tool to interact with PACS via Pydicom
- [ ] #65 Refactor naming for frontend
- [ ] #66 Refactor naming for backend
- [ ] #70 Compatible logging system for example tool
- [ ] #71 New database design implementation
- [ ] #77 Dependency Upgrades
- [ ] #78 Upgrade Pydantic
- [ ] #89 Fix frontend so we can see step progress
- [ ] #95 Fix Cypress Testing
- [ ] #101 Docker Compose for Orthanc Dockers
- [ ] #106 Change Status Schema

## Burndown
![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/44876465/ebc11929-5802-469a-8bce-c7057793e506)




# MVP Summary
- Currently our app runs the original job_monitoring_app that is integrated with the orthanc_logger_agent which receives mock jobs and uses to trackerapi to log these into the database and show them on the front end

# Features added
- Added implementation to orthanc_logger_agent
- Integration between trackerapi and orthanc_logger_agent
- Refactoring of job_monitoring_app 


# Metrics
- Points Planned: 54
- Total points accomplished: 39
- Backend test coverage: 96
- Frontend test coverage: 74
- TrackerApi test coverage: 74



# Problems Faced and Resolutions

- Importing the trackerapi module into the orthanc_data_logging module was difficult due to the import structure of the job_monitoring_app and the structure of our project. We resolved this by modifying the import structure and our PYTHONPATH variable.

- Changing the schema of the backend proved to be harder than expected because of all the references to the old schema throughout the project. There are still some unknown errors as to why the schema change made by us is still encountering issues. This is high priority and needs to be explored ASAP.

- A lot of bugs with the job_monitoring_app, many of which take a long time to debug due to lack of familiarity with the methods they used and lack of documentation. We are currently combing through the job_monitoring_app to create extensive documentation and comments.



# Main Goals for Sprint 3

- Make major changes to the database schema to be made my Zach and Audrey

- Implement the receiver agent fully to a minimum viable product


# Retrospective

## Things that worked:

- Despite having an increase in outside obligations for some team members, we were still able to accomplish a lot this sprint getting new functionality integrated with the old functionality.

- Our ability to document code and make our code cleaner and more readable has improved by a lot. This will make our project much easier to modify as we move forward.

- Our issue creation and tracking has improved since last sprint, which was one of our main goals for this sprint

- We discovered a lot of issues that worked and didn't work regarding process and implemented them, including pull request etiquette and documentation

- Gained a much deeper understanding of the old code base as we continue to dive into it


## Things that could be improved:

- We need to make smaller more modular pull requests so that integrating new code into our main branch isn't so much of a hassle. We end up producing a lot less bugs this way and create more code at a faster pace

- Meeting agendas are something that we have not been implementing that would expedite our process and make us more efficient

- Better timeboxing of issues when creating new things to add to our project


## Plans for improvement:

- Had a meeting about pull requests and understanding best practices for implementing new code (ie make pull requests smaller and modular)

- Put an agenda in our meeting minutes for non-scrum meetings






