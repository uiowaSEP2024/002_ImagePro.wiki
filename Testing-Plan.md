We'll continue leveraging the comprehensive tests developed for our backend, frontend, and trackerapi directories within the job-monitoring-app. Currently, our testing workflows are set up to execute our test suite automatically with every PR submission. Our testing suite includes frameworks such as pytest, Jest, and Cypress. Our example-tool directory won't undergo testing as it serves as a simulation of our client.
A significant aspect of our project involves Dockerizing our components. We plan to use Docker compose to set up a test suite that we can run against all of our dockerized components.

As part of our deployment strategy to AWS, accompanied by Docker and Kubernetes, we will thoroughly test our deployment setup. To achieve this, we're planning to implement a CD AWS workflow in GitHub Actions. This workflow will deploy to a staging environment, conduct thorough tests, and subsequently authorize deployment to production.


Manual End-to-End Testing and Linting​
Environment Setup: Use Docker Compose to mimic production.​
Track all Manual test in our wiki​
Hedolint - linter for Dockerfiles​
Multistage Building​
Add testing stage to the build process​
Can only proceed with build if the testing stage passes​
Pumba​
Can artificially introduce adverse network conditions (packet loss, latency, etc)​
Test robustness of Docker containers​
Docker Bench​
Automated tool for checking Docker containers against security benchmarks


