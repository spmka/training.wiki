## Content
* We add the Angular Material package to our project
* We modify the app to use Angular Material ui components
* We add some icons to our list of logistic systems
* We start with css grid layout
* We discuss about em and rem
* We change the icons to icon buttons that call a method when clicked
* We do some fun animations

## Adding Angular Material package to a project
* Open a terminal window in VSCode
* cd into the client directory
* Run the command "*ng add @angular/material*"
* Press 3 times *Enter* to accept the defaults

      ng add @angular/material
      Installing packages for tooling via npm.
      Installed packages for tooling via npm.
      ? Choose a prebuilt theme name, or "custom" for a custom theme: Indigo/Pink        
      ? Set up global Angular Material typography styles? No
      ? Set up browser animations for Angular Material? Yes
      UPDATE package.json (1378 bytes)
      ✔ Packages installed successfully.
      UPDATE src/app/app.module.ts (693 bytes)
      UPDATE angular.json (3820 bytes)
      UPDATE src/index.html (486 bytes)
      UPDATE src/styles.scss (181 bytes) 
* Run "*npx ngcc*" in the terminal window this will compile all Angular Material components for the new Angular [Ivy](https://angular.io/guide/ivy) renderer, this is only needed once

## Modifying the code to use Angular Material
* The installation of Angular Material added some global (for all components) styles to *src/styles.scss* we add a light grey background to the body element:

      html {
        height: 100%;
      }

      body {
        height: 100%;
        margin: 0;
        font-family: Roboto, "Helvetica Neue", sans-serif;
        font-size: 14px;
        background-color: #eeeeee;
      }

* We add 2 imports for material buttons and material cards to *app.module.ts*
    For each component we use, we must import the corresponding module, later we create an own module for material components.
    The relevant import can be found in the api section of the Angular Material component, for example for buttons here at the top of the page: https://material.angular.io/components/button/api

      import {MatButtonModule} from '@angular/material/button';
      import {MatCardModule} from '@angular/material/card';
      ...
      imports: [
        ...
        MatButtonModule,
        MatCardModule
      ],
* We make our buttons in *app.component.html* to [material buttons](https://material.angular.io/components/button/examples):

      <button mat-raised-button color="primary" [routerLink]="['/']">Home</button>
      <button mat-raised-button color="primary" [routerLink]="['dashboard']" routerLinkActive="active-route">Dashboard</button>
* We display our logistic systems via [material cards](https://material.angular.io/components/card/overview):

      <div *ngIf="logisticSystems.length === 0">
        <mat-card>
          <mat-card-title>Error</mat-card-title>
          <mat-card-content>No logistic systems found!</mat-card-content>
        </mat-card>
      </div>

      <mat-card *ngFor="let logisticSystem of logisticSystems">
        <mat-card-title>{{logisticSystem.id}}</mat-card-title>
        <mat-card-content>{{logisticSystem.name}}</mat-card-content>
      </mat-card> 

* We remove most of our styling from *app.component.scss* and replace it with

      :host {
        display: block;
        padding: 10px;
      }

      button ~ button {
        margin-left: 10px;
      }

      .active-route {
        transform: translateX(10px) scale(1.2);
        margin-bottom: 10px;
      }

## Icons
* We use [Material Design Icons](https://material.io/resources/icons/?style=outline)
* In *src/index.html* there is a reference to the material icons font in a production environment the better way is to use svg icons that are served from the production server so that we are independent from the font served from google.

      <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
    svg icons are explained [here](https://material.angular.io/components/icon/overview#svg-icons)

## Documentation Links
* https://material.angular.io/
* https://material.angular.io/guide/getting-started
* https://material.angular.io/components/categories
* https://material.io/resources/icons/?style=outline
* https://material.angular.io/components/icon/overview#svg-icons
* https://css-tricks.com/snippets/css/complete-guide-grid/
* https://medium.com/code-better/css-units-for-font-size-px-em-rem-79f7e592bb97