# 05-01-24 Working Meeting
Members: Ivan, Zach, Audrey, Michal ~6hrs

We now have everything deployed on AWS and our minikube local environment works with no bugs. We do have a few bugs in our AWS environment. We realized that our frontend is making way too many calls to our backend and it is causing our database to crash. We have attempted to refactor some code to lessen the calls. We can successfully pull data from our Orthanc servers, spin up kube jobs, and view results on the frontend it is just very slow and the database sometimes crashes.

Next steps are fixing the calls to the database and creating the rest of our documentation.

***

# 04-29-24 Working Meeting
Members: Ivan, Zach, Audrey, Michal ~6hrs

We spent most of the time getting our Orthanc deployed to AWS. We also attempted to create an EC2 instance for the hospital Orthanc but might take a different direction. Our minikube environment is running fully but we just need to work on some minor bugs such as: data not being removed from the internal orthanc. Spent most of the 6 hours today debugging various things but overall made lots of great progress.

***

# 04-22-24 - 04-26-24 Working Meetings
Members: Ivan, Zach, Audrey, Michal ~12hrs

We spent the whole week working on AWS and Kubernetes. Zach and Ivan have made great progress on the cluster we have in AWS. They are still trying to work through some Fargate issues and might switch courses and not use Fargate due to EFS issues. Audrey and Michal have made great progress on getting the rest of our app (orthanc, study handler, trackerapi) working in minikube. As of 4-26 the whole pipeline seems to be connected and running as we were able to see the study and its events in the database. Next steps for minikube is setting up correct urls so we can actually navgiate via frontend.

This whole week was LOTS of trial and error but a great learning experience for everyone.

***

# 04-17-24 Working Meeting /Scrum
Members: Ivan, Zach, Audrey, Michal ~2hrs

Agenda:
- Ivan and Zach work on AWS
- Audrey and Michal work on kubernetes

What was done:
- Ivan and Zach have made really good progress on AWS. They deployed frontend, backend, database as EC2 clusters and are working on deploying our small kube system to EKS. It is a lot of trial and error but they have made good progress working through bugs
- Michal and Audrey fixed the sonar cloud complaints on the yaml files and merged the open PR. Audrey worked on created a kube deployment and service for PACS and got it working with no errors.

Next steps:
- Keep working on getting the whole system in EKS.
- Create kubernetes deployment/service for the receiver agent and listening agent
- Verify these new kube pods can communicate

***


# 04-15-24 Working Meeting
Members: Ivan, Zach, Audrey, Michal ~2hrs

Agenda:
- Each of us create an AWS account with correct permissions
- Each of us download AWS cli
- discuss next steps

What was done:
- Discussion of this weeks work.
- EKS cli and AWS cli was downloaded and Ivan created new AWS accounts for the team. We will use fargate.
- Audrey and Michal attempted to figure out how much resources need to be allocated for our kube cluster we want to deploy to aws. Going to test out some default values and try those, can always reallocate.

Next steps:
- Merge PR once we allocate resources in the manifests.
- Zach and Ivan will pair on deploying and setting up AWS
- Audrey and Michal will work on creating manifests for the study listener and study handler, and then refactoring the pvc connection so that it communicates with a PACS, and lastly refactoring the study handler so that it can be parameterized.

***

# 04-11-24 Scrum
Members: Ivan, Zach, Audrey, Michal ~20mins

- Zach, Audrey, Ivan are stuck on implementing the ingress but verified that the backend, frontend, and database can all communicate
- We have decided to put ingress on hold for now and focus on deploying what we have to AWS
- Michal is almost done with getting his deployments working for handling the studies and communicating to the pacs servers
- Next step is to get what we have working in minikube deployed to EKS on AWS

***


# 04-10-24 Working meeting / Scrum
Members: Ivan, Zach, Audrey, Michal ~1.5hrs

Agenda: 
* Work on ingress
* Get the backend deployment connected to the database persistant volume

What was done:
- Ivan was able to get the backend communicating with the database and he created an ingress resource for the frontend
- Zach was troubleshooting storage on his laptop and had to restart his minikube
- Audrey was able to add ingress to her minikube cluster and can now visit the frontend via the cluster ip

To-do:
- get the ingress resource working (need to configure dns)
- connect the frontend to the backend/database

***



# 04-09-24 Working meeting
Members: Ivan, Zach, Audrey ~40mins

Agenda: 
- Work on ingress

What was done:
- Met briefly to discuss our progress on kube deployments.
- Ivan was able to get all the yaml files created to spin up our database. 
- Audrey found more resources for applying ingress controllers and creating ingress resources

This meeting was cut short and we are meeting tomorrow morning

***


# 04-08-24 Scrum
Members: Ivan, Zach, Audrey, Michal ~30mins

- Prepped for our demo this morning
- Discussed priorities for this week (kube deployment)
- Audrey, Zach, and Ivan plan to meet up tomorrow to work on applying ingress
- Audrey has a PR up for updating the seed file
- Michal has a PR up for updating our dicom classifier

***


# 04-08-24 Scrum
Members: Ivan, Zach, Audrey, Michal ~30mins

- Prepped for our demo this morning
- Discussed priorities for this week (kube deployment)

***

# 04-07-24 Working meeting
Members: Michal, Audrey, Zach, ~1.5 hours

Agenda:
- Prep for our demo

What was done:
- Discovered a bug with our dockerized brainmask tool and spent time debugging that the bash script is not working correctly so we reverted to just running the python file instead of the docker 
- Recorded our demo to prep for tomorrow's presentation

***

# 04-05-24 Scrum
Members: Ivan, Zach, Audrey, Michal ~40mins

- Audrey has a PR up for studies page
- Michal is working on a study handler in minikube and gave a little demo on minikube and kubectl
- Ivan showed his work so far on separating the agent however we might put it on the backburner until we get deployment working since we have a MVP
- Zach, Audrey, Ivan plan to meet this weekend to research more kubernetes, specifically ingress

At some point over the weekend we will record our demo and get our mvp polished up. As of right now our priorities are deployment, creating a user manual, increasing frontend test coverage, and updating our seed file to prepare for our demo.

***


# 04-03-24 Scrum
Members: Zach, Audrey, Michal ~15mins

- Zach made good progress on dropdowns, will have PR up soon
- Audrey making good progress on studies page
- Michal continuing development with minikube

***


# 04-01-24 Scrum / Retro
Members: Ivan, Zach, Audrey, Michal ~30mins
Sprint 4 retro notes are in sprint 4 wiki page

- Audrey is continuing work on updating the studies page
- Zach is continuing work on creating dropdowns on sign up
- Ivan is continuing work with separating functionality of our agent
- Michal is continuing development with minikube

***

# 03-29-24 Scrum
Members: Ivan, Zach, Audrey, Michal ~30mins

- Ivan is continuing work on separating functionality within the receiver agent.
- Michal is continuing research on our deployment to kubernetes.
- Audrey created a PR for removal of api key generation and will start looking at implementing an admin dashboard.
- Zach will start looking at adding dropdowns for selecting a hospital/provider on signup.

***


# 03-27-24 Scrum
Members: Ivan, Zach, Audrey, Michal ~30mins

- Ivan is working on separating our receiver agent so that we have one docker for listening and another for the study pipeline.
- Michal is continuing research on our deployment to kubernetes
- Audrey and Zach created a PR for the user table changes
- Zach is continuing work on Sphinx autodocs, we are running into a CI testing failure at the moment
- Audrey is beginning work on removing the api key generation from the provider role

***


# 03-25-24 Scrum
Members: Ivan, Zach, Audrey, Michal ~1.5 hr

- In depth discussion on next steps for structuring providers and api keys and attributes needed for the PACs table
- Zach and Audrey are continuing progress on updating the user table
- Ivan is finishing up getting the Orthanc docker working within the compose
- Zach continuing progress on Sphinx autodocs
- Michal continuing researching kubernetes and our deployment strategy

We created a diagram during this meeting. See the Diagrams 3-25-24 page in our wiki.

General Notes:
- We will want an admin view that consists of viewing all studies (can choose which hospital we want to view studies for) and viewing all providers and their api_keys.

- We want to remove functionality of being able to generate api_keys on the frontend. Instead when a provider is created we will generate an api_key and hardcode it to that user. Basically we will have 1 profile (provider user account) for each provider. We will seed this. In the real world the provider provides a product but for the scope of our project right now, providers and products are the same thing.

- A provider will still want to view the analytics of studies performed by their product.

- A hospital user will still want to view studies they’ve sent.

- When a user signs up they will have the option to choose hospital or provider. If they choose hospital they will need to select which hospital. 

- A hospital can be associated with multiple pacs. 

- We plan to use EKS and Fargate for deployment. This might change as we look into how to host PACS at static ip addresses.

***

# 03-22-24 Scrum 
Members: Zach, Michal, Audrey ~30 mins

- Progress made on Sphinx autodocs, can we find a way to make it look better and automate creation?
- chore made to delete old teams docs
- Michal has done some research on AWS and Kubernetes and which route we should go

TODO:
- Research more into sphinx autodocs and address the issues noted above (Zach)
- Get started on remaining db changes (Zach, Audrey)
- Continue AWS research (Michal)

***


# 03-20-24 Retro/Sprint Planning
Members: Audrey, Michal, Ivan, Zach ~30 mins

Notes for sprint 3 retro can be found on sprint 3 wiki. We also planned out points and issues for sprint 4.

***

# 03-19-24 Working Meeting
Members: Audrey, Michal, Ivan, Zach ~1.5 hours

Agenda: 
- Discuss midterm presentation
- Continue working on Dockerizing

We began work on our midterm presentation. Still debugging our docker connections. They can communicate but now we are running into CORS errors.

***


# 03-18-24 Working Meeting
Members: Audrey, Michal, Ivan ~2.5 hours

Agenda:
- fix error in step 4
- work on Dockerizing

We had a community programming/debugging session to work through the bugs we found in step 4 prior to spring break. Ended up having to rewrite some code and managed to fix the bug. Our receiver agent was creating too many studies and never created a deliverables directory which caused the code to error out. Running into an issue with connecting the frontend, backend, and database Docker containers together. This will need to be worked on further.

***

# 03-08-2024 Working Meeting
Members: Audrey, Zach ~20 mins

Agenda: 
- test the job config to study config branch

Zach and Audrey did some more testing on job to study config branch after reordering some migrations. Some downgrade errors were occuring but these were fixed by adding a default value to a column.


***

# 03-07-2024 Working Meeting
Members: Audrey, Zach, Ivan, Michal ~2 hours

Agenda: 
- go over Dockerfile for frontend 
- discuss the bug we currently have in main

The Dockerfile for the frontend is good to go for now. Audrey, Ivan, and Zach paired on trying to fix the bug in main. This bug occurred when trying to create a study in the orthanc receiver agent and log. We discovered that we were trying to slice into a dictionary so we slightly modified some code and were able to get the agent to run. Now we are running into an error with our BrainTool and this still needs to be looked into. Audrey worked on finishing up renaming job configurations to study configurations in our db schema and while the team tested the branch Michal discovered that the migrations do not work if there is already data in the db. Zach and Audrey paired on this error and reordered some migrations.


***



# 03-04-2024 Scrum
Members: Ivan, Zach, Audrey, Michal ~30 mins

Updated some wiki pages and issues to prep for our SCM meeting with Curt. Zach and Audrey are finishing up the db schema changes for studies, should hopefully have it done by EOD. Michal is working on building out the functionality for the receiver agent to connect orthanc servers and our logger. Ivan/Michal are still working on Dockerizing the rest of our application.

***



# 03-01-2024 Working Meeting
Members: Ivan, Zach, Audrey ~1 hr

Agenda:
- Pair on db schema changes

Zach and Audrey continued pairing on the db schema changes using our new process we discussed in Scrum this morning. It is going much better. We are making small commits and then plan to squash them. Ivan demonstrated the new dockerfile he created for the example tool and how it builds. It is quite large so Ivan and Michal are going to pair on how to make it smaller. We plan to continue working on this items over the weekend and early next week.

***

# 03-01-2024 Scrum
Members: Ivan, Michal, Zach, Audrey ~30 mins

Had an in depth discussion on how to manage our db schema changes. We decided that we will do it directory by directory since the backend can run without the frontend. Ivan gave a demo on cherry picking and squashing commits via the git GUI in pycharm. Ivan and Michal discussed how we can use Docker Network to create a comprehensive local development environment that will significantly sped up our development process.

Action Items:
- Watch the docker network video Ivan linked in Teams chat


***

# 02-29-2024 Working Meeting
Members: Zach, Audrey, Michal ~1 hr

Agenda:
- Michal demo automatic data retrieval from PACS

Overview:
We each gave a brief overview of the directories we are currently working in (Audrey -frontend, Zach -backend, Michal -example tool). Zach and Audrey paired on attempting to update the db schema to rename jobs to studies. It is a lot of work and we need to figure out how to do it more modularly.

***

# 02-26-2024 Sprint Planning
Members: Ivan, Zach, Audrey, Michal ~30mins

- Moved issues into our Sprint 3 project
- Estimated how many points we can complete this sprint, see Sprint 3 wiki
- Created two new milestones for this sprint 

***

# 02-26-2024 Scrum
Members: Ivan, Zach, Audrey, Michal ~20mins

- Generated our burndown chart for sprint 2
- Zach and Audrey are still troubleshooting migrations
- Ivan and Michal will be working on flushing out the receiver agent this week
- Zach and Audrey will continue making db schema changes

***

# 02-23-2024 Sprint Retro
Members: Ivan, Zach, Audrey ~30mins

Details are in Sprint 2 Wiki page

***

# 02-22-2024 Working Meeting
Members: Ivan, Zach, Audrey ~1hr

- Got some PRs reviewed and merged
- Zach and Audrey began working on changing our event model to accept another enum role ("pending")
- Showed new frontend changes
- Closed some issues and modified start and end dates to prep for retro

***

# 02-21-2024 Scrum
Members: Ivan, Zach, Audrey ~15mins

- Ivan created/merged a PR for docstrings
- Audrey realized 2 of Cypress tests are failing and created a bug issue

Discussed what is left to be done for the week:
* Zach/Ivan -> fixing pr 80-connect-logger-to-api
* Audrey -> frontend changes


***

# 02-20-2024 Working Meeting
Members: Ivan, Zach, Audrey ~30mins

- Ivan helped Zach with his environment setup and running our logger and example tool
- Zach gave us a rundown on our updated database schema courtesy of Michal

***

# 02-19-2024 Working Meeting
Members: Ivan, Zach, Audrey ~3hrs

- Zach created an updateEvent function and necessary routing to connect the trackerapi with our logger tool.
- Ran into tons of import issues on all of our environments, Ivan helped and gave a crash course on symlinks and setting up virtual environments (took about 2 hrs to resolve the issues)
- Audrey looked at the jobs component of the frontend to determine how the steps of the jobs were getting pulled and displayed from the backend
- We can successfully run the app and see the job configuration that was created in our logger but are getting Key Errors/500 errors when running our logger so we still have some work to do



***


# 02-19-2024 Scrum
Members: Ivan, Zach, Audrey

- Ivan worked on dockerizing the orthanc server
- Zach and Audrey will pair on connecting the logger with the trackerapi later today. Some work needs to be done to update the backend and create some more methods in the trackerapi
- Our team priority this week is to finish up connecting the logger to the trackerapi so that our MVP for sprint 2 can produce a general job configuration

Action Items:
* Figure out how to test docker images

***




# 02-15-2024 Working Meeting
Members: Ivan, Zach, Audrey, Michal ~1.5hrs

- Michal and Audrey worked on getting pytest to exclude certain directories
- Worked on testing presentation
- Discussed orthanc logger Ivan and Michal created
- Created a high level diagram and had a discussion on what will need to be added to our database design in order to support tech providers, hospitals, and PACS
- Michal and Zach paired on how to connect the orthanc logger to the trackerapi

***

# 02-14-2024 Scrum
Members: Ivan, Zach, Audrey 20 mins

- Ivan and Michal created a PR the initial setup for a pyorthanc server and logging system
- We discussed our testing plan to prep for our presentation
- Zach and I will continue to work through database design, will get more info on what needs to be added in tomorrow's working meeting

***

# 02-13-2024 Working Meeting
Members: Ivan, Michal  4h

- Implemented Orthanc PACS servers for the internal system and the mock hospital
- Analyzed and design the logging system for the project. Crucially, we identified different logging needs for various stakeholders:
    - Hospitals do not care about the inner workings of products and want to see simpler steps
    - Our clients want to know when and why their product fail. They will want tailored logging system for their products
- Discussed the system organization and design to manage multiple components
- Implemented initial logging to the data receiver system
- Implemented initial logging to the example medical imaging product

***


# 02-13-2024 Working Meeting
Members: Zach, Audrey, Michal, Ivan 30 min

- Discussed the testing strategy for our project and work on the presentation
- Discussed the tasks for the sprint
- Discussed questions for the last year team - Zach is meeting with them

***


# 02-12-2024 Working Meeting
Members: Zach, Audrey ~1 hr

- Created a few issues regarding diagram creation and the billing feature
- Paired on creating an ER diagram of the original job-monitoring-app

***


# 02-12-2024 Scrum
Members: Zach, Audrey, Michal, Ivan ~20 mins

- Not a lot of work done over the weekend, no updates
- Discussed high level scope of sprint 2
> 1. ER Diagrams (Zach and Audrey)
> 2. Finish up AWS deployment and Orthanc setup (Ivan and Michal)
> 3. Enchance example tool's logging (Ivan and Michal)
- Michal informed he will be gone next week
- Created a high level diagram of our application
- Planning to meet later today to create user stories and community program

***

# 02-09-2024 Sprint 1 Retro
Members: Zach, Audrey, Michal, Ivan ~30 mins

Notes about this meeting is in the Sprint 1 Wiki


***

# 02-09-2024 Scrum

Members: Zach, Audrey, Michal, Ivan ~20 mins

- Discussed and finished up work on Sprint 1 wiki
- Determined we need a better process for issues, will discuss more during retro later today

***

# 02-08-2024 Working Meeting

Members: Zach, Audrey, Michal, Ivan ~2.5 hours

- Walked through SonarCloud and made sure everyone could see the dashboard
- Spent time debugging our backend environment and updating user manual
- Debugged a failing unit test in our Ruff pr and got it merged (took most of the meeting)
- Fixed instances of duplicate code
- Began working on Sprint 1 wiki and had a burn down chart discussion

Action Items:
- [x] Finish up Sprint 1 wiki
- [x] Finish up burn down chart generation
- [ ] Talk to Curt about raising threshold for duplicate code percentage
- [ ] Plan for sprint 2

***

# 02-08-2024 Working Meeting

Members: Zach, Audrey, Michal, Ivan   ~2 hours

- Demonstrated mock script for creating jobs 
- Set up Ivan with correct permissions in AWS 
- Got ruff set up as pre-commit hook 
- Went through all of our issues and filled out correct fields and close what needed to be closed

Goals:
- Get burndown chart tool set up (Zach)
- Deploy job-mon-tool to AWS (Team)
- Manage different dependency files (Ivan)
- set up sonarcloud (blocked at the moment) (Audrey)
- look into creating artifacts for test coverage (Audrey)
- finish research on frontend (Audrey)
- Create testing plans and wrap-up for sprint 1

***

# 02-07-2024 Scrum

Members: Zach, Audrey, Michal, Ivan   ~40 min

- Discussing PR for medical imaging creation tool
  - This will be used to simulate interactions between hospitals and medical imaging companies 
- Sonarcloud static analysis will get set up when we get permissions from Curt
- Have multiple stand alone apps with different dependency files, we need a development env that contains all req files and the app contains links to each file.
- Need to investigate the app more and figure out how to run mockscript

Goals:
- Get burndown chart tool set up (Zach)
- Deploy job-mon-tool to AWS (Team)
- Manage different dependency files (Ivan)
- set up sonarcloud (Audrey)
- Create testing plans and wrap-up for sprint 1

***

# 02-05-2024 Scrum

Members: Zach, Audrey, Michal, Ivan

- Weekend was busy for everyone, emphasizing pair programming this week to make sure we get some deliverables done
- Michal making progress on the example medical imaging product pipeline
- Get Amazon CLI installed on everyones devices this week
- Updating rule sets on Github: requires status checks, deployments to succeed for merging to main


Goals:
- Set up sonar or other static analysis tool
- Understanding the job workflows on job-monitoring-app and how those are set up
- Deploy job-monitoring-app to AWS by sprint end

***

# 02-01-2024 Sprint Planning/Working Meeting (Two sessions)

Members: Zach, Audrey, Michal, Ivan

Topics:
- Discussed user story and pull request templates, made some modifications, merged
- Made sure everybody was able to install and run the old job-monitoring-app project
- Adding job-monitoring-app to our github repo
- Investigating job-monitoring-app, need to better understand how each part works and what the capabilities are
- Setting up AWS for our team
- Creating issues and path forward

TODO:
- Create Docker pipeline for jobs (Michal)
- Set up AWS for team (Ivan, Michal)
- Understand job-monitoring-app, what are the 'jobs', how are the input into the system, etc.. (Zach, Audrey)
- Fill out issues on Github for moving forward (Team)
- Improve Wiki with standards (Team)
- Integrate job-monitoring-repo (Zach, Ivan)

***

# 01-31-2024 Sprint Planning/Discussion

Members: Zach, Ivan, Michal

Topics:
- Should we reuse job-monitoring-app and improve on it? How we will go about it?
  - The plan is to integrate the job-monitoring-app and enhance it
- What AWS services are we going to need and how will we access them?
  - AWS EKS/ECS, Ivan is going to set up root account


TODO:
- Create user stories and fill backlog
- Create any other templates necessary for development
- Fully run the job-monitoring-app and contact their development team member
- Set up AWS
- Integrate job-monitoring-app repo with ours

***

# 01-29-2024 Scrum

Members: Zach, Ivan, Michal, Audrey

Topics:
- discussed job-monitoring-app repo and how we will be doing DevSecOps and enchancing their application.
- AWS, Docker, firewalls
- Delved more into what docker will be used for


TODO:
- Continue our book report research
- brainstorm user stories
- AWS

***

# 01-25-2024 Project Discussion (First team meeting)

Members: Zach, Ivan, Michal, Audrey

Topics:
- discussed our project pitch for the company
- Ivan and Michal gave high level overview of what our project is
- Came up with a solid full technical stack
- discussed the use of AWS and Docker


TODO:
- Continue our book report research
- brainstorm user stories
- AWS

***

# 01-24-2024 Project Pitch with Prof. Johnson

Members: Zach, Ivan, Michal, Audrey

Topics:
- discussed our project pitch for the company
- learned of a python api project that we could potentially use for our project


TODO:
- set up times to meet
- project pitch for class
