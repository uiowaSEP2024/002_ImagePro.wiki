Dates: 3-29-24  --> 4-19-24

# Tasks Completed
- [x] 



# Tasks Leftover
- [ ] 


## Burndown



# MVP Summary
Our system is able to accept connections from the hospital, process the data automatically and pass it through our mock client's product, and return the product results back to the hospital while monitoring all those steps in the system and providing live visualizations for providers and hospitals in our frontend app.

We also have a completely functional local Dockerized environment

The technical improvements include:
- AWS EKS cluster set up with some configurations set. Were able to deploy a piece of our system to EKS successfully
- Receiver loop and listening agent for studies separated successfully



# Metrics
- Points Planned: 31
- Points Completed: 32
- Backend test coverage: 97
- Frontend test coverage: 74
- TrackerApi test coverage: 94



# Problems Faced and Resolutions
 - AWS is a beast and figuring out how to do things properly took a lot of time. To win it just took a lot of man hours.
 - Kubernetes and getting our system properly configured was also very difficult with a lot of pieces. Our strategy for this and the AWS problem was to divide in to two teams and conquer. This is a strategy we have been using for a while and worked pretty well, especially since we have good communication and documentation for the other members to crosstrain for our parts and vice versa.

# Main Goals for Sprint 6
- Get all of our components deployed to EKS on AWS


# Retrospective

## Things that worked:

- Extended sprint and we took advantage of that. Made fantastic progress with our local minikube environment and our initial deployment to AWS (EKS).
- Paired programming. We split into two teams (AWS, Kubernetes) and tackled a lot more than we would've if we community programmed.

## Things that could be improved:

- We need to optimize Dockers in kubernetes with here files. Our organization of these isn't the best.
- Lots of trial and error happened this sprint. If we had documentation of what we tried vs didn't try development would go a lot faster.
- Our user manual. 

## Plans for improvement:

- Creating a User/developer manual that explains our entire app
- Communicate what we've tried to the team. Whether that be in teams or in our codebase.


