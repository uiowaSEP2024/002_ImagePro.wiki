Dates: 2-12-24  --> 2-23-24


Points Planned: 54

Points completed: 39



# Tasks Completed
- [x] #37 Better Project Views
- [x] #47 Update Templates
- [x] #48 ER Diagram of old job-mon-app
- [x] #49 ER Diagram for new app
- [x] #62 Set up Orthanc Configs for Client and Example Tool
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
- [ ] #73 Acceptance Testing
- [ ] #77 Dependency Upgrades
- [ ] #78 Upgrade Pydantic
- [ ] #89 Fix frontend so we can see step progress
- [ ] #95 Fix Cypress Testing
- [ ] #101 Docker Compose for Orthanc Dockers
- [ ] #106 Change Status Schema

## Burndown




# MVP Summary


# Features added


# Metrics
- Total points accomplished: 
- Backend test coverage: 96
- CDK infra test coverage: 
- Frontend test coverage: 74
- TrackerApi test coverage: 



# Problems Faced and Resolutions

- Importing the trackerapi module into the orthanc_data_logging module was difficult due to the import structure of the job_monitoring_app and the structure of our project. We resolved this by modifying the import structure and our PYTHONPATH variable.

- Changing the schema of the backend proved to be harder than expected because of all the references to the old schema throughout the project. There are still some unknown errors as to why the schema change made by us is still encountering issues. This is high priority and needs to be explored ASAP.

- A lot of bugs with the job_monitoring_app, many of which take a long time to debug due to lack of familiarity with the methods they used and lack of documentation. We are currently combing through the job_monitoring_app to create extensive documentation and comments.



# Main Goals for Sprint 3


# Retrospective

## Things that worked:
- 



## Things that could be improved:

- We need to make smaller more modular pull requests so that integrating new code into our main branch isn't so much of a hassle. We end up producing a lot less bugs this way and create more code at a faster pace





## Plans for improvement:


