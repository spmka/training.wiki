## Content
* We create a new component our dashboard, using the plugin *NX Console*
* We create an Angular route to navigate to our new dashboard
* We display data using Angular *Interpolation*
* We use the structural directives "**ngFor*" and "**ngIf*"
* We style the output via scss

## Create a new Angular Component with NX-Console
* Select the *NX-Console* Icon in the sidebar
* Select *Generate*
* Select *@schematics/angular - component*
* Add the name of the new component: "*Dashboard*"
* Select "*scss*" as style for our "css" styles
* Jump to "*Skip Tests*" (we don't want a *.spec.ts file, we do our tests with cypress.io)
* Tick the checkbox "*skipTests*"
* In the terminal window at the bottom we can see the corresponding "*ng generate*" CLI command which is executed in dry run mode, whenever we change something

    ![](https://github.com/spmka/training/blob/master/doc/images/nx-console-4.jpg)

* Click the "*Run*" button on the top left to execute the command, now the "*ng generate*" command is executed and modifies files

    ![](https://github.com/spmka/training/blob/master/doc/images/nx-console-5.jpg)

* Instead of using *NX-Console* we could also type in the "*ng generate*" command by hand with the same effect

![](https://github.com/spmka/training/blob/master/doc/images/nx-console-1.jpg)

![](https://github.com/spmka/training/blob/master/doc/images/nx-console-2.jpg)

![](https://github.com/spmka/training/blob/master/doc/images/nx-console-3.jpg)

## Create a new Angular Route to our new dashboard
* Modify *app.component.html*

       <h1>Control Tower</h1>
       <router-outlet></router-outlet>

  *router-outlet* is a placeholder for the content of the component that is loaded by the route we navigate to

* Modify *app-routing.module.ts*

      import {NgModule} from '@angular/core';
      import {Routes, RouterModule} from '@angular/router';
      import {DashboardComponent} from './dashboard/dashboard.component';

      const routes: Routes = [
        {
          path: "dashboard",
          component: DashboardComponent
        }
      ];

      @NgModule({
        imports: [RouterModule.forRoot(routes)],
        exports: [RouterModule]
      })
      export class AppRoutingModule {}

    We define a route "*dashboard*" with its component "*DashboardComponent*".
    The component will be loaded and displayed whenever we navigate to "*http://localhost:4200/dashboard*"

## Documentation links
* https://angular.io/guide/template-syntax#interpolation-
* https://angular.io/guide/template-syntax#binding-syntax-an-overview
* https://angular.io/guide/template-syntax#binding-types-and-targets
* https://angular.io/guide/structural-directives
* https://nx.dev/angular/getting-started/nx-and-cli