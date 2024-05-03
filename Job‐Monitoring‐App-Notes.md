
# Demoing the app (OUTDATED)
[link to issue](https://github.com/uiowaSEP2024/002_ImagePro/issues/44)

trackerapi/demo/mockscript.py: shows a demo of how the process works.
- they create a trackerapi() object with an api key
- register the trackerApi()'s job configuration
- create a trackerJobApi() object by calling tracker.create_job  (see trackerapi/trackerpi/api.py)
  this also seems to create a job in the database as well
- for each step, they call trackerJobApi.send_event, this creates an event in the db and returns a           
  trackerEventAPI object
-  This file is important for seeing what items you need in the db or set up prior to sending a job to the db

## TrackerApi 
[link to issue](https://github.com/uiowaSEP2024/002_ImagePro/issues/21)

trackerapi/trackerapi/api.py:
- has the backend routes initialized in the file
- TrackerAPI object contains its api key, base url, and other urls needed for http requests. 
  Contains methods for making post and get requests to the specified backend routes.
  createJob() makes a post request that creates the job in the db and reqturns a TrackJobAPI object. 
  This object that contains the original TrackerAPI object and the provider_job_id. This object as
  well as the TrackerAPI object can both call sendEvent() which creates an event in the db and returns a TrackerEventAPI object, which does not seem to have a use that I can tell.

## Backend Research 
[link to issue](https://github.com/uiowaSEP2024/002_ImagePro/issues/19)

The backend is expecting the request to have a header named "x-api-key" with the api key as its value. The api key is then pulled from the header.

Before creating a job, the necessary data must be in the db (provider_id, job_configuration)



backend/routers folder:
- These are relevant in that they are the urls that the trackerapi uses to make its http requests. 


backend/app/dependencies.py: *******
- Contains OAuth function for obtaining requesters credentials from the cookies 'access token' field
- this file needs a closer look

backend/app/services:
- Python files in this folder contain functions for interacting with the database. Used by dependencies.py, routers, and other files.

backend/schemas:
- FastAPI uses these schemas to automatically parse request bodies in http requests into json format and populate objects. Ex: in backend/app/routers/events.py, the create_event function has a parameter event of type schemas.EventCreatePublic. That schema defines the json format for the event and the request body data is used to populate this json object, which is then inserted into the 'event' parameter.

## Frontend Research 
[link to issue](https://github.com/uiowaSEP2024/002_ImagePro/issues/18)

It looks like our Frontend is comprised of React components and tested using Jest. I believe we are all unfamiliar with that so some outside learning will need to happen.

As far as features, provider accounts have 4 main things they can do:
1. Generate reports (.csv files)
2. View job analytics 
3. Generate API keys for jobs
4. View jobs

Customer accounts have 1 main feature:
1. View jobs

I see fit to keep all current features.
For future enhancements to the frontend:
- Have different views for job analytics. Like a pie chart, line graph, etc and make them exportable.
- Possibly show a preview of a generated .csv report. Right the provider has no idea what the report looks like until they download it. 
- Let the provider choose which columns (?) they want in their generated report before downloading it.

