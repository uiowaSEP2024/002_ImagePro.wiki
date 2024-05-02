Dates: 2-24-24  --> 3-9-24

# Tasks Completed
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

# Tasks Leftover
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






# MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

The technical improvements include:
- redesigned database (renaming of tables, new tables added)
- functional medical data management (PACS) servers
- dockerized system components (PACS)
- redesigned and integrated frontend (new icons, displays all steps and shows statuses)


# Metrics
- Points Planned: 45
- Points Completed: 47
- Backend test coverage: 96
- Frontend test coverage: 74
- TrackerApi test coverage: 94



# Problems Faced and Resolutions
- Modifying the schema required major changes to the app and was difficult to do in a modular fashion. We had to design a pattern of changing the schema and app in specific steps where we add tests for new functionality, add the new functionality, modify the app so any obsolete functionality is no longer used, and then finally remove the old functionality and change the database schema again.
- Faced alot of trouble with connecting the dockers to work together in docker compose. Ran into a lot of CORS errors but were able to resolve this by adding the needed urls to the "allow-origins" option.



# Main Goals for Sprint 4
We plan to fully focus on the deployment to AWS that initially utilizes the docker network and can be transitioned to Kubernetes in the following sprints. We also plan on finishing up the database redesign which will consist of heavily modifying the users table and schema



# Retrospective

## Things that worked:

- Community programming enabled us to debug new code at a high rate. These sessions also served to cross-train members on other parts of the app so that everyone knows what is going on. These were also the times where we got pull requests merged, which went faster thanks to the increased cross training and communication of the team.

- Came up with good processes for tackling complex problems by breaking it down into smaller pieces BEFORE coding and implementing code in a planned fashion.

## Things that could be improved:

- Some issues created are still pretty large and would be more useful if broken down into smaller parts that could be tackled. Now that we have a better understanding of the project and where its going, this should be easier to do.



## Plans for improvement:

- At our planning meeting we will focus on making smaller, more modular issues. These should preferably be 5 points at the most. More time needs to be spent by the team on estimating these issues.
