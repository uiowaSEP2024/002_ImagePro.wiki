Dates: 4-20-24  --> 5-3-24

# Tasks Completed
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

# Tasks Leftover
- [ ] #175 User/Dev Manual



## Burndown
![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/44876465/c69ee559-c5a6-4a3e-9523-538257a8924d)




# MVP Summary
Our system is able to accept connections from the hospital PACS, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

This sprint we were able to successfully deploy our entire application on AWS and access/use it online.



# Metrics
- Points Planned: 78
- Points Completed: 75
- Backend test coverage: 97
- Frontend test coverage: 73
- TrackerApi test coverage: 94



# Problems Faced and Resolutions
Many, many, many problems and lots of hours spent debugging them. We had numerous DNS issues, 401 authorization issues, and other minor bugs. We often got to together as a group and debugged our way through them. The amount of bugs experienced in our kubernetes configurations and AWS EKS set up is too much to go through, but together as a team we grinded through all of them to create a working product.


# Retrospective

## Things that worked:
- Pair programming was incredibly beneficial. We split into two teams and powered through AWS and kube. This sprint was mainly just a whole lot of man hours and elbow grease.


## Things that could be improved:
- Ideally there would have been more organization with bug handling and documenting of the process during the implementation, but due to time constraints we struggled with this during sprint 6.



## Plans for improvement:
- Document as we go, not after
- Don't wait so long to begin deployment. Deploy early and deploy often, even if its just a small piece of the overall system.
