Dates: 3-18-24  --> 3-29-24

# Tasks Completed
- [x] #126 Update user tables
- [x] #119 Sphinx Autodocs
- [x] #149 Remove API Key generation from provider
- [x] #146 Dockerize orthanc receiver



# Tasks Leftover
- [ ] #117 Homogenize step and event
- [ ] #127 Update studies table to have new information
- [ ] #153 Update sign up
- [ ] #152 Create admin dashboard
- [ ] #155 Base Kubernetes Deployment
- [ ] #157 Docker PreCommit Lint


## Burndown






# MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

The technical improvements include:
- redesigned database (updated roles in user table from customer, provider to hospital, provider, admin)
- removal of api key generation from provider to prep it for an admin only functionality
- Sphinx autodocs to further enhance our application's documentation
- Dockerizing our receiver agent
- Refactoring our receiver agent into two separate entities: listening agent, study pipeline agent


# Metrics
- Points Planned: 
- Points Completed: 
- Backend test coverage: 97
- Frontend test coverage: 74
- TrackerApi test coverage: 94



# Problems Faced and Resolutions
- 



# Main Goals for Sprint 5
We plan to finish up our planned frontend enhancements: an admin dashboard and having dropdowns on sign up to choose a hospital/provider.
We also plan to focus on the deployment to AWS to Kubernetes which will require more research and practice using minikube.



# Retrospective

## Things that worked:

- 


## Things that could be improved:

- After having our testing plan meeting with Curt he suggested we get our frontend coverage to 80%+.

## Plans for improvement:

- 
