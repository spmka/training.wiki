## Content
* We discuss what a service is in contrast to a component
* We create a service to load our logistic systems
* We discuss a better error handling using the result concept

## Creating the service 
* Open a new terminal in VSCode and cd into the client folder
* Run the command *ng generate service logistic-systems/LogisticSystems --skip-tests* which...

    - Creates the folder *client/src/app/logistic-systems*
    - Creates a file *client/src/app/logistic-systems/logistic-systems.service.ts* (note the *.service.ts* suffix of the filename 
    - Creates a class *LogisticSystemsService* (note the *Service* suffix of the class name)

## Getting help form Angular for creating a service
* Open a new terminal in VSCode and cd into the client folder
* Run the command *ng generate service --help*
      ng generate service --help

      Generates and/or modifies files based on a schematic.
      usage: ng generate service <name> [options]

      arguments:
        schematic
          The schematic or collection:schematic to generate.
        name
          The name of the service.

      options:
        --defaults 
          When true, disables interactive input prompts for options with a default.
        --dry-run (-d)
          When true, runs through and reports activity without writing out results.
        --flat 
          When true (the default), creates files at the top level of the project.
        --force (-f)
          When true, forces overwriting of existing files.
        --help 
          Shows a help message for this command in the console.
        --interactive 
          When false, disables interactive input prompts.
        --lint-fix 
          When true, applies lint fixes after generating the service.
        --project 
          The name of the project.
        --skip-tests 
          When true, does not create "spec.ts" test files for the new service.

      Help for schematic service
      Creates a new, generic service definition in the given or default project.
      arguments:
        name
          The name of the service.

      options:
        --flat 
          When true (the default), creates files at the top level of the project.
        --lint-fix 
          When true, applies lint fixes after generating the service.
        --project 
          The name of the project.
        --skip-tests 
          When true, does not create "spec.ts" test files for the new service. 

