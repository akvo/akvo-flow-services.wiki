####Tasks
1. ingests zip files from s3
2. geocodes incoming data
3. creates and saves new instance if needed
4. saves question-answers
5. fires summarizers in queue

####Pipeline
#####Ingest data from queue
1. Subscribe to ingest queue, to which several publishers publish incoming data. For example: a service listening to the device messages that there is data waiting, a web form, changes made on the website. Each message in this queue has a type, which defines what type it is: "device-zip", "web-form", "dashboard-edit", etc. Each

2. ads fdsa 

#####Geocode
