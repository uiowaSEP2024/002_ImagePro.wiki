Dates: 2-24-24  --> 3-9-24

(wip needs to be updated when we close issues as a team)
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

![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/66237799/7cad899c-d771-43f2-a492-ef91445b1d9b)





# MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

The technical improvements include:
- redesigned database (renaming of tables, new tables added)
- functional medical data management (PACS) servers
- dockerized system components (PACS)
- redesigned and integrated frontend (new icons, displays all steps and shows statuses)


# Features added



# Metrics
- Points Planned: 61
- Points Completed: 42
- Total points accomplished: 
- Backend test coverage: 
- Frontend test coverage: 
- TrackerApi test coverage: 



# Problems Faced and Resolutions



# Main Goals for Sprint 4
We plan to fully focus on the deployment to AWS that initially utilizes the docker network and can be transitioned to Kubernetes in the following sprints. We also plan on finishing up the database redesign which will consist of heavily modifying the users table and schema



# Retrospective

## Things that worked:



## Things that could be improved:




## Plans for improvement:
