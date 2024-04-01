Dates: 3-18-24  --> 3-29-24

# Tasks Completed
- [x] #126 Update user tables
- [x] #119 Sphinx Autodocs
- [x] #149 Remove API Key generation from provider
- [x] #146 Dockerize orthanc receiver
- [x] #60 Creating Docker Compose for local development
- [x] #58 Dockerizing Backend and Frontend



# Tasks Leftover
- [ ] #117 Homogenize step and event
- [ ] #127 Update studies table to have new information
- [ ] #153 Update sign up
- [ ] #152 Create admin dashboard
- [ ] #155 Base Kubernetes Deployment
- [ ] #157 Docker PreCommit Lint


## Burndown

![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/44876465/41d9cdf7-6a7b-4119-87da-e01c21ca7b99)


# MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

The technical improvements include:
- redesigned database (updated roles in user table from customer, provider to hospital, provider, admin)
- removal of api key generation from provider to prep it for an admin only functionality
- Sphinx autodocs to further enhance our application's documentation
- Dockerizing our receiver agent
- Refactoring our receiver agent into two separate entities: listening agent, study pipeline agent


# Metrics
- Points Planned: 35
- Points Completed: 21
- Backend test coverage: 97
- Frontend test coverage: 74
- TrackerApi test coverage: 94



# Problems Faced and Resolutions
 - We had a shortened amount of time to complete work on this sprint, and Zach was unavailable for a portion of it so despite planning for less work to be done, we still fell a little short of the mark. In the future we might need to communicate more about planning and if we get into a similar situation we should pivot and adjust what we want to get done for the sprint end.



# Main Goals for Sprint 5
We plan to finish up our planned frontend enhancements: an admin dashboard and having dropdowns on sign up to choose a hospital/provider.
We also plan to focus on the deployment to AWS to Kubernetes which will require more research and practice using minikube.



# Retrospective

## Things that worked:

- We have found a good process for working together on issues and making incremental changes while keeping a working MVP. We have just continued to use this process and it is serving us well

- With a more limited sprint, we did a really good job of setting goals that seemed reachable for this time.


## Things that could be improved:

- After having our testing plan meeting with Curt he suggested we get our frontend coverage to 80%+.

- Make some sort of documentation to track the research that was done that didn't contribute to anything technical, as that progress is not tracked and makes it seem like we didn't do as much work as we did.

## Plans for improvement:

- Add more frontend testing

- Document research on wiki or other public tool



