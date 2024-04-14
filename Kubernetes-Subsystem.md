This is a description of our first kubernetes subsystem.

## Overview

This subsystem implements the internal part of our system around the client product. There are three main components:
- Dummy Study Handler
- Brainmask Product
- Persistent Volume allowing for centralized data storage and access

The dummy study handler executes as a kubernetes job. It first sends the data (our test data placed inside the docker container) to the PV. Then using Kubernetes API it spins up another job - the brainmask product light which takes the data from PV and runs the product logic. After job creation, it monitors the brainmask job using the Kubernetes API. Once the job finishes, it continues to check if the job outputs are accessible inside the PV and then completes.

### Future expansion
In the full system, we will replace the dummy study handler with the actual study handler that can connect to internal docker and Tracker API. Instead of placing data, it will tell the internal Orthanc where to download the data and will pass it to the brainmask job. All steps will be logged as in the current system and finally the deliverables will be pointed back to internal orthanc.

## Kubernetes Subsystem Components

1. **Dummy Study Handler (Python script)** - this script implements 4 components:
- function to move the data to the correct location in PV
- function for Brainmask Job creation
- function for Job completion monitoring - loop waiting for job to finish
- main that organizes and runs the functions together with confirming that the results can be find

2. **Dummy Study Handler (Dockerfile)** - dockerfile to create the image for the python script. Additionally it copies the test data to within the container so we can send it to PV.

3. **Dummy Study Handler Job (YAML)** - job manifest that points to the docker container, mounts the pod at the correct location and attaches the data-pvc.

4. **Brainmask Tool Light (Dockerfile)** - dockerfile for the brainmask tool light

5. **Data PVC (YAML)** - claim that sets up a storage space that can be accessed by multiple pods. In Kubernetes when you specify PVC without explicit PV, it will **automatically create a PV**

6. **Permissions (YAMLs)** - there are 3 files that make up our permissions:
- Role
- Role Binding
- Service Account
The permissions are crucial to allow on job to access information about the other and manipulate them using Kubernetes API

7. **Debug Pod (YAML)** - this is a pod that usis built in Busybox. It allows us to run the equivalent of the "docker exec -it" and get into the system to confirm the correct data.


## Executing the subsystem

1. Start minikube

`minikube start`

2. Setup Docker env

`eval $(minikube -p minikube docker-env)`

3. Build brainmask tool light docker image (ensure you are in base repo directory)

`bash build_brain_mask_tool_light_docker.sh`

4. Build study handler docker image

`cd small_k8s_system`

`cp -r  ../example_data/CAIPIRINHA_SPACE_Neuro_Head_Examples test_data`

`docker build --tag study_handler:v0.1 --label study_handler --file Dockerfile_study_handler .`

5. Setup permissions

`kubectl apply -f role.yaml`

`kubectl apply -f role_binding.yaml`

`kubectl apply -f service_account.yaml`

6. Setup PVC

`kubectl apply -f data-pvc.yaml`

7. Run the study job

`kubectl apply -f dummy_study_handler_job.yaml`

8. Look at the jobs and pods

`kubectl get jobs`

`kubectl get pods`

9. Once you see that the pods have status "Completed", run debug pod to confirm correct execution.

`kubectl apply -f pvc_debug_pod.yaml`

`kubectl exec -it debug-pod -- sh`

`ls`

`cd data`

`ls`

At this point you should see deliverables, input and output directories. You can go in there and confirm you see usual data.

`exit`

10. Additional debugging

You can see the logs - all the print messages and other information from the python scripts

`kubectl get pods`

grab the pod id and execute

`kubectl logs <pod_id>`

11. Delete everything and close the minikube

`kubectl delete pods --all`

`kubectl delete jobs --all`

`minikube delete`
