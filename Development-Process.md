This page contains the overview of the work completed in each of the project's sprints.

<details>
<summary><b>Sprint 1</b></summary>

# Sprint 1

## Tasks Completed
- [x] AWS set up #20
- [x] API research #21
- [x] Static code analysis tool - Sonar #9
- [x] Example code analysis 
- [x] Backend research #19
- [x] Issue templates #1
- [x] Git LFS #39
- [x] Initial Pre-Commit setup with Black #3
- [x] Initial Repo Setup #4
- [x] Wiki page - Motivation #25
- [x] Initial .gitignore setup #5
- [x] Pull request template and issues #14
- [x] Hospital viewing studies in progress #32
- [x] Integrating code bases #16
- [x] Frontend research #18
- [x] Merge .github folders #27
- [x] Merge precommit files #28
- [x] Initial GH actions workflows - static analysis #23
- [x] Create example Medical Imaging tool #31
- [x] Deploy job-mon-app locally to create a job #44

## Tasks Leftover
- [ ] Set up AWS accounts and authentication #33
- [ ] Better project views #37
- [ ] Adding correct permissions for Amazon CDK #29
- [ ] Reorganize code base #40

## Burndown

![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/106177326/69941ca2-b90d-4c4e-b0dc-353b1449ac8f)


## MVP Summary
We successfully set up the old project (the job monitoring app) and are able to run example jobs and track their status.

## Features added
We spent this sprint learning the job-monitoring-app and getting it working for all of our environments. Because of this no new features were added. We plan to enhance and add new features to the 'Tracker' app in future sprints.

## Metrics
- Total points accomplished: 39 out of 53
- Backend test coverage: 96%
- CDK infra test coverage: 89%
- Frontend test coverage: 73%
- TrackerApi test coverage: 93%

## Problems Faced and Resolutions
1. Getting workflows to pass
* We had multiple instances where our CI workflows would fail. A few problems we faced were due to permissions, out of date versions, and being unable to find files due to incorrect imports. We did pair-programming to fix most of these issues. When we implemented ruff as a pre-commit hook we discovered a failing unit test in a workflow. This was difficult to track down and to try and resolve this issue we ran tests on specific commits to see where the failure originated.
2. Getting the backend (postgres) running for some of our environments.
* Both Ivan and I came accross an error with postgres due to no role for postgres existing. We both ran the command createuser -s postgres to solve this.
3. Finding burn-down chart tools
* We could not find a good tool to generate a burn-down chart for our sprint. We currently use excel as a means to create a very simple chart. We are still working on deciding what and how to generate these charts.


## Main Goals for Sprint 2
1. Lower our duplicate code percentage
2. Finish getting our app deployed on AWS
3. Create more robust documentation for the backend, especially around postgres
4. Modify Example Tool to simulate real-world product running in the system

## Retrospective

### Things that worked:

- Communication was really effective. Everyone did good at participating at every meeting, coding together, asking questions
  and providing help.

- Documentation of issues and processes is going well. We have extensive documentation on our processes and information
  on the various components of our app and project. We also have good meeting minutes.

### Things that could be improved:

- Need a less generic pull request template. Add more templates for chores. Comment out example text on templates.

- Need to schedule a sprint set up meeting where we create sufficient amount of issues and
  populate the next sprint's backlog. This should be done before we start on the sprint. Proper tracking 
  processes need to be documented in Standards. This included labeling, adding issues to the project, dating the issues at 
  creation and at completion, and modifying the milestones and other criteria at the beginning and throughout the sprint.

- Smaller issues and pull requests. We need to break down our tasks that we are tackling into smaller more manageable
  pieces.

- Get everyone's environment configured correctly so that we are all on the same settings and can run our applications
  consistently.

### Plans for improvement:

- Sprint start-up meeting to populate backlog and configure our tracking tools to ensure process is moving smoothly.
  Along with that, ensuring that all issues are configured correctly with labels, dates, etc.

- More research on certain milestones that are giving us big obstacles (AWS)

</details>

<details>
<summary><b>Sprint 2</b></summary>

# Sprint 2

Dates: 2-12-24  --> 2-23-24

## Tasks Completed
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

## Tasks Leftover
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


## MVP Summary
- Currently our app runs the original job_monitoring_app that is integrated with the orthanc_logger_agent which receives mock jobs and uses to trackerapi to log these into the database and show them on the front end

## Features added
- Added implementation to orthanc_logger_agent
- Integration between trackerapi and orthanc_logger_agent
- Refactoring of job_monitoring_app 


## Metrics
- Points Planned: 54
- Total points accomplished: 39
- Backend test coverage: 96
- Frontend test coverage: 74
- TrackerApi test coverage: 94



## Problems Faced and Resolutions

- Importing the trackerapi module into the orthanc_data_logging module was difficult due to the import structure of the job_monitoring_app and the structure of our project. We resolved this by modifying the import structure and our PYTHONPATH variable.

- Changing the schema of the backend proved to be harder than expected because of all the references to the old schema throughout the project. There are still some unknown errors as to why the schema change made by us is still encountering issues. This is high priority and needs to be explored ASAP.

- A lot of bugs with the job_monitoring_app, many of which take a long time to debug due to lack of familiarity with the methods they used and lack of documentation. We are currently combing through the job_monitoring_app to create extensive documentation and comments.



## Main Goals for Sprint 3

- Make major changes to the database schema to be made my Zach and Audrey

- Implement the receiver agent fully to a minimum viable product


## Retrospective

### Things that worked:

- Despite having an increase in outside obligations for some team members, we were still able to accomplish a lot this sprint getting new functionality integrated with the old functionality.

- Our ability to document code and make our code cleaner and more readable has improved by a lot. This will make our project much easier to modify as we move forward.

- Our issue creation and tracking has improved since last sprint, which was one of our main goals for this sprint

- We discovered a lot of issues that worked and didn't work regarding process and implemented them, including pull request etiquette and documentation

- Gained a much deeper understanding of the old code base as we continue to dive into it


### Things that could be improved:

- We need to make smaller more modular pull requests so that integrating new code into our main branch isn't so much of a hassle. We end up producing a lot less bugs this way and create more code at a faster pace

- Meeting agendas are something that we have not been implementing that would expedite our process and make us more efficient

- Better timeboxing of issues when creating new things to add to our project


### Plans for improvement:

- Had a meeting about pull requests and understanding best practices for implementing new code (ie make pull requests smaller and modular)

- Put an agenda in our meeting minutes for non-scrum meetings

</details>

<details>
<summary><b>Sprint 3</b></summary>

# Sprint 3

Dates: 2-24-24  --> 3-9-24

## Tasks Completed
- [x] #106 Change Status Schema
- [x] #95 Fix Cypress Testing
- [x] #89 Fix Frontend so we can see steps progress
- [x] #113 Update jobs to studies
- [x] #115 Make hospital table
- [x] #116 Make provider table
- [x] #121 Use ENV File for API key
- [x] #124 Create PACS table
- [x] #125 Create Product table
- [x] #57 Dockerize Example tool
- [x] #129 Decrease size of BrainTool Docker image
- [x] #118 Orthanc Reciever Agent to download stable studies
- [x] #57 Dockerize Example tool
- [x] #135 hacky workaround for orthanc receiver agent
- [x] #114 Update job configurations to study configuration
- [x] #70 Compatible logging system for example tool
- [x] #64 Return Results to client via Orthanc
- [x] #58 Dockerizing Frontend and Backend

## Tasks Leftover
- [ ] #127 Update studies table to have new information
- [ ] #60 Create a docker compose for local development
- [ ] #77 Dependency Upgrades
- [ ] #78 Upgrade pydantic
- [ ] #65 Refactor Naming for frontend
- [ ] #66 Refactor Naming for backend
- [ ] #117 Homogenize step and event
- [ ] #126 Update user tables


## Burndown
<img width="500" alt="Sprint3Burndown" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/57544141/09680e20-a74f-4abf-87f6-f41a9ff36832">



## MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

The technical improvements include:
- redesigned database (renaming of tables, new tables added)
- functional medical data management (PACS) servers
- dockerized system components (PACS)
- redesigned and integrated frontend (new icons, displays all steps and shows statuses)


## Metrics
- Points Planned: 45
- Points Completed: 47
- Backend test coverage: 96
- Frontend test coverage: 74
- TrackerApi test coverage: 94



## Problems Faced and Resolutions
- Modifying the schema required major changes to the app and was difficult to do in a modular fashion. We had to design a pattern of changing the schema and app in specific steps where we add tests for new functionality, add the new functionality, modify the app so any obsolete functionality is no longer used, and then finally remove the old functionality and change the database schema again.
- Faced alot of trouble with connecting the dockers to work together in docker compose. Ran into a lot of CORS errors but were able to resolve this by adding the needed urls to the "allow-origins" option.



## Main Goals for Sprint 4
We plan to fully focus on the deployment to AWS that initially utilizes the docker network and can be transitioned to Kubernetes in the following sprints. We also plan on finishing up the database redesign which will consist of heavily modifying the users table and schema



## Retrospective

### Things that worked:

- Community programming enabled us to debug new code at a high rate. These sessions also served to cross-train members on other parts of the app so that everyone knows what is going on. These were also the times where we got pull requests merged, which went faster thanks to the increased cross training and communication of the team.

- Came up with good processes for tackling complex problems by breaking it down into smaller pieces BEFORE coding and implementing code in a planned fashion.

### Things that could be improved:

- Some issues created are still pretty large and would be more useful if broken down into smaller parts that could be tackled. Now that we have a better understanding of the project and where its going, this should be easier to do.



### Plans for improvement:

- At our planning meeting we will focus on making smaller, more modular issues. These should preferably be 5 points at the most. More time needs to be spent by the team on estimating these issues.

</details>

<details>
<summary><b>Sprint 4</b></summary>

# Sprint 4

Dates: 3-18-24  --> 3-29-24

## Tasks Completed
- [x] #126 Update user tables
- [x] #119 Sphinx Autodocs
- [x] #149 Remove API Key generation from provider
- [x] #146 Dockerize orthanc receiver
- [x] #60 Creating Docker Compose for local development
- [x] #58 Dockerizing Backend and Frontend



## Tasks Leftover
- [ ] #117 Homogenize step and event
- [ ] #127 Update studies table to have new information
- [ ] #153 Update sign up
- [ ] #152 Create admin dashboard
- [ ] #155 Base Kubernetes Deployment
- [ ] #157 Docker PreCommit Lint


## Burndown

![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/44876465/41d9cdf7-6a7b-4119-87da-e01c21ca7b99)


## MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

The technical improvements include:
- redesigned database (updated roles in user table from customer, provider to hospital, provider, admin)
- removal of api key generation from provider to prep it for an admin only functionality
- Sphinx autodocs to further enhance our application's documentation
- Dockerizing our receiver agent
- Refactoring our receiver agent into two separate entities: listening agent, study pipeline agent


## Metrics
- Points Planned: 35
- Points Completed: 21
- Backend test coverage: 97
- Frontend test coverage: 74
- TrackerApi test coverage: 94



## Problems Faced and Resolutions
 - We had a shortened amount of time to complete work on this sprint, and Zach was unavailable for a portion of it so despite planning for less work to be done, we still fell a little short of the mark. In the future we might need to communicate more about planning and if we get into a similar situation we should pivot and adjust what we want to get done for the sprint end.



## Main Goals for Sprint 5
We plan to finish up our planned frontend enhancements: an admin dashboard and having dropdowns on sign up to choose a hospital/provider.
We also plan to focus on the deployment to AWS to Kubernetes which will require more research and practice using minikube.



## Retrospective

### Things that worked:

- We have found a good process for working together on issues and making incremental changes while keeping a working MVP. We have just continued to use this process and it is serving us well

- With a more limited sprint, we did a really good job of setting goals that seemed reachable for this time.


### Things that could be improved:

- After having our testing plan meeting with Curt he suggested we get our frontend coverage to 80%+.

- Make some sort of documentation to track the research that was done that didn't contribute to anything technical, as that progress is not tracked and makes it seem like we didn't do as much work as we did.

### Plans for improvement:

- Add more frontend testing

- Document research on wiki or other public tool

</details>

<details>
<summary><b>Sprint 5</b></summary>

# Sprint 5

Dates: 3-29-24  --> 4-19-24

## Tasks Completed
- [x] #153 Update sign up
- [x] #162 Research Kube and AWS (Ivan)
- [x] #161 Research Kube and AWS (Audrey)
- [x] #163 Research Kube and AWS (Zach)
- [x] #167 Update seed.py
- [x] #169 Update dicom conversion
- [x] #152 Create Admin Dashboard
- [x] #148 Remove old docusaurus documentation
- [x] #177 Deploy frontend to AWS EKS




## Tasks Leftover
- [ ] #173 Deploy subsystem to ECK
- [ ] #160 Increase frontend test coverage
- [ ] #174 Kubernetes (PACS, agent, loop)
- [ ] #175 User/Developer Manual
- [ ] #176 Public Deployment


## Burndown
<img width="400" alt="Screenshot 2024-04-22 at 11 01 47 AM" src="https://github.com/uiowaSEP2024/002_ImagePro/assets/57544141/7daad253-36b6-47a5-b025-902b7aa57cfe">



## MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

We also have a completely functional local Dockerized environment

The technical improvements include:
- AWS EKS cluster set up with some configurations set. Were able to deploy a piece of our system to EKS successfully
- Receiver loop and listening agent for studies separated successfully



## Metrics
- Points Planned: 31
- Points Completed: 41
- Backend test coverage: 97
- Frontend test coverage: 74
- TrackerApi test coverage: 94



## Problems Faced and Resolutions
 - AWS is a beast and figuring out how to do things properly took a lot of time. To win it just took a lot of man hours.
 - Kubernetes and getting our system properly configured was also very difficult with a lot of pieces. Our strategy for this and the AWS problem was to divide in to two teams and conquer. This is a strategy we have been using for a while and worked pretty well, especially since we have good communication and documentation for the other members to crosstrain for our parts and vice versa.

## Main Goals for Sprint 6
- Get all of our components deployed to EKS on AWS


## Retrospective

### Things that worked:

- Extended sprint and we took advantage of that. Made fantastic progress with our local minikube environment and our initial deployment to AWS (EKS).
- Paired programming. We split into two teams (AWS, Kubernetes) and tackled a lot more than we would've if we community programmed.

### Things that could be improved:

- We need to optimize Dockers in kubernetes with here files. Our organization of these isn't the best.
- Lots of trial and error happened this sprint. If we had documentation of what we tried vs didn't try development would go a lot faster.
- Our user manual. 

### Plans for improvement:

- Creating a User/developer manual that explains our entire app
- Communicate what we've tried to the team. Whether that be in teams or in our codebase.

</details>

<details>
<summary><b>Sprint 6</b></summary>


# Sprint 6

Dates: 4-20-24  --> 5-3-24

## Tasks Completed
- [x] #180 Use ImageInsights instead of BotImage
- [x] #179 Update repo main README
- [x] #178 Kubernetes (study, trackerapi)
- [x] #174 Kubernetes (pacs, agent, loop)
- [x] #173 Deploy system to ECK
- [x] #182 Study Job Bug
- [x] #188 Setup persistant storage
- [x] #189 Expose cluster to internet
- [x] #190 Create https connection for cluster
- [x] #191 Deploy Study System to EKS
- [x] #192 Deploy and expose frontend via EKS
- [x] #193 Deploy static orthanc for receiving input data
- [x] #194 Deploy and expose backend

## Tasks Leftover
- [ ] #175 User/Dev Manual



## Burndown
![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/44876465/c69ee559-c5a6-4a3e-9523-538257a8924d)




## MVP Summary
Our system is able to accept connections from the hospital PACS, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

This sprint we were able to successfully deploy our entire application on AWS and access/use it online.



## Metrics
- Points Planned: 78
- Points Completed: 75
- Backend test coverage: 97
- Frontend test coverage: 73
- TrackerApi test coverage: 94



## Problems Faced and Resolutions
Many, many, many problems and lots of hours spent debugging them. We had numerous DNS issues, 401 authorization issues, and other minor bugs. We often got to together as a group and debugged our way through them. The amount of bugs experienced in our kubernetes configurations and AWS EKS set up is too much to go through, but together as a team we grinded through all of them to create a working product.


## Retrospective

## Things that worked:
- Pair programming was incredibly beneficial. We split into two teams and powered through AWS and kube. This sprint was mainly just a whole lot of man hours and elbow grease.


### Things that could be improved:
- Ideally there would have been more organization with bug handling and documenting of the process during the implementation, but due to time constraints we struggled with this during sprint 6.



### Plans for improvement:
- Document as we go, not after
- Don't wait so long to begin deployment. Deploy early and deploy often, even if its just a small piece of the overall system.

</details>