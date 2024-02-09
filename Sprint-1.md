# Tasks Completed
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

# Tasks Leftover
- [ ] Set up AWS accounts and authentication #33
- [ ] Better project views #37
- [ ] Adding correct permissions for Amazon CDK #29
- [ ] Reorganize code base #40

## Burndown

![image](https://github.com/uiowaSEP2024/002_ImagePro/assets/106177326/69941ca2-b90d-4c4e-b0dc-353b1449ac8f)


# MVP Summary
We successfully set up the old project (the job monitoring app) and are able to run example jobs and track their status.

# Features added
We spent this sprint learning the job-monitoring-app and getting it working for all of our environments. Because of this no new features were added. We plan to enhance and add new features to the 'Tracker' app in future sprints.

# Metrics
- Total points accomplished: 39 out of 53
- Backend test coverage: 96%
- CDK infra test coverage: 89%
- Frontend test coverage: 73%
- TrackerApi test coverage: 93%



# Problems Faced and Resolutions
1. Getting workflows to pass
* We had multiple instances where our CI workflows would fail. A few problems we faced were due to permissions, out of date versions, and being unable to find files due to incorrect imports. We did pair-programming to fix most of these issues. When we implemented ruff as a pre-commit hook we discovered a failing unit test in a workflow. This was difficult to track down and to try and resolve this issue we ran tests on specific commits to see where the failure originated.
2. Getting the backend (postgres) running for some of our environments.
* Both Ivan and I came accross an error with postgres due to no role for postgres existing. We both ran the command createuser -s postgres to solve this.
3. Finding burn-down chart tools
* We could not find a good tool to generate a burn-down chart for our sprint. We currently use excel as a means to create a very simple chart. We are still working on deciding what and how to generate these charts.


# Main Goals for Sprint 2
1. Lower our duplicate code percentage
2. Finish getting our app deployed on AWS
3. Create more robust documentation for the backend, especially around postgres
4. Modify Example Tool to simulate real-world product running in the system

# Retrospective

## Things that worked:

- Communication was really effective. Everyone did good at participating at every meeting, coding together, asking questions
  and providing help.

- Documentation of issues and processes is going well. We have extensive documentation on our processes and information
  on the various components of our app and project. We also have good meeting minutes.

## Things that could be improved:

- Need a less generic pull request template. Add more templates for chores. Comment out example text on templates.

- Need to schedule a sprint set up meeting where we create sufficient amount of issues and
  populate the next sprint's backlog. This should be done before we start on the sprint. Proper tracking 
  processes need to be documented in Standards. This included labeling, adding issues to the project, dating the issues at 
  creation and at completion, and modifying the milestones and other criteria at the beginning and throughout the sprint.

- Smaller issues and pull requests. We need to break down our tasks that we are tackling into smaller more manageable
  pieces.

- Get everyone's environment configured correctly so that we are all on the same settings and can run our applications
  consistently.

## Plans for improvement:

- Sprint start-up meeting to populate backlog and configure our tracking tools to ensure process is moving smoothly.
  Along with that, ensuring that all issues are configured correctly with labels, dates, etc.

- More research on certain milestones that are giving us big obstacles (AWS)


