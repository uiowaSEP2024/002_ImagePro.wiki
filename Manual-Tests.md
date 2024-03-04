Template Manual Tests
***

 ### Test Case ID: [Unique Identifier]
**Title**: [Brief title describing the test case]

**Prerequisites**:
- [Any prerequisites or setup required before testing]

**Steps**:
1. [Step 1]
2. [Step 2]
3. [Step n]

**Expected Result**:
- [Describe the expected outcome of the test]

**Actual Result**:
- (To be filled by the tester)

**Status**:
- (To be filled by the tester, e.g., Passed, Failed, Blocked)

**Notes**:
- (Additional observations, issues encountered, or steps to replicate a problem)

***

 ### Test Case ID: 01
**Title**: Dockerized Orthanc Works 

**Prerequisites**:
- Ensure Docker is installed

**Steps**:
1. Run `create_and_run_orthanc_docker.sh`
2. Select Internal Orthanc when prompted

**Expected Result**:
- Orthanc is port forwarded to localhost:8026
- Orthanc can communicate with Example hospital orthanc 

**Actual Result**:
- Orthanc is port forwarded to localhost:8026
- Orthanc can communicate with Example hospital orthanc 

**Status**:
- Passing 

***

 ### Test Case ID: 02
**Title**: Dockerized Example tool Works

**Prerequisites**:
- Ensure Docker is installed

**Steps**:
1. Run `build_brain_mask_tool_docker.sh`
2. Run `example_run_brain_mask_tool_docker.sh`

**Expected Result**:
- Docker image is built after step 1
- Docker Container is run successfully and then destroyed after running  

**Actual Result**:
- Docker image is built after step 1
- Docker Container is run successfully and then destroyed after running  

**Status**:
- Passing 

***
