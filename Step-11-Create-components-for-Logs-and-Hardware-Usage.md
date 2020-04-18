## Content
* We create a component to show log entries per system
* we create a component to show hardware usage per system
* We show the created components when we click on the corresponding icon of a system
    - Therefore we create 2 new routes
    - We use parameter data for our routes
* We create 2 services to get the data from the backend
* We play a bit with sass, [class] 

## Create new components
* Use the *nx console* to generate the components:
    - LogEntries
    - HardwareUsage
* Or run the commands 
    - "*ng generate component --name=LogEntries --style=scss --skipTests*"
    - "*ng generate component --name=HarwareUsage --style=scss --skipTests*"

## Create new services
* Use the *nx console* to generate the services:
    - LogEntries
    - HardwareUsage
* Or run the commands 
    - "*ng generate service --name=LogEntries --path=src/app/log-entries --skipTests*"
    - "*ng generate service --name=HardwareUsage --path=src/app/hardware-usage --skipTests*"

## Documentation Links
* https://angular.io/api/common/NgClass
