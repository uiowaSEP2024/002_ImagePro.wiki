We'll continue leveraging the comprehensive tests developed for our backend, frontend, and trackerapi directories within the job-monitoring-app. Currently, our testing workflows are set up to execute our test suite automatically with every PR submission. Our testing suite includes frameworks such as pytest, Jest, and Cypress. Our example-tool directory won't undergo testing as it serves as a simulation of our client.

As part of our deployment strategy to AWS, accompanied by Docker and Kubernetes, we will thoroughly test our deployment setup. To achieve this, we're planning to implement a CD AWS workflow in GitHub Actions. This workflow will deploy to a staging environment, conduct thorough tests, and subsequently authorize deployment to production. (need more here)

A significant aspect of our project involves Dockerizing our components. Consequently, we'll test all Docker images by running our test suite during the image building process to ensure everything operates as expected. For instance, when constructing the image for our frontend, we'll execute our Jest testing suite. (need more here)

