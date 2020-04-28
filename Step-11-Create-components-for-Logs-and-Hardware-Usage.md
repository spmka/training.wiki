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
    (use --dry-run to test)
    - "*ng generate component LogEntries --skip-tests*"
    - "*ng generate component HarwareUsage --skip-tests*"

## Create new services
* Use the *nx console* to generate the services:
    - LogEntries
    - HardwareUsage
* Or run the commands 
    (use --dry-run to test)
    - "*ng generate service log-entries/LogEntries --skip-tests*"
    - "*ng generate service hardware-usage/HardwareUsage --skip-tests*"

## Documentation Links
* https://angular.io/api/common/NgClass
