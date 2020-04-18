## Content
* We create 3 sub components for the hardware usage 
* We discuss container components and presentational components
* We add the 3 sub components to the hardware usage component
* We modify the Server to deliver changing data
* We load new data from the Server every 5 seconds

## Creating new components
* We create a component for cpu usage, disk usage and threads

      ng generate component hardware-usage/CpuUsage --skip-tests
      ng generate component hardware-usage/DiskUsage --skip-tests 
      ng generate component hardware-usage/Threads --skip-tests  

## Documentation Links
* https://angular.io/guide/template-syntax#input-and-output-properties
* https://www.w3schools.com/js/js_timing.asp