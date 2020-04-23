## Content
* We setup our Angular app to use http calls
* We modify *app.component.ts* to have a *ngOnInit()* method see [Angular Lifecycle Sequence](https://angular.io/guide/lifecycle-hooks#lifecycle-sequence)
* We create a first http request to our server 
* We start client and server in 2 VSCode terminal windows. In each terminal we run the command npm start but in different folders (client and server)
* The server call does not work because of [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing), we see a corresponding error message in the console of the browser 
* We create a proxy configuration to access our server
* We call our server successfully
* We discuss Observables, Promises, Async Await and the Event Loop
* We discuss error handling for Observables, Promises and Async Await

## Setup Angular to use http calls
* We add the *HttpClientModule* as an imported module to the file *app.module.ts*

    Add the *import {}* statement at the top of the file
    
    Add *HttpClientModule* to the *imports:* section

      import {BrowserModule} from '@angular/platform-browser';
      import {NgModule} from '@angular/core';
      import {HttpClientModule} from '@angular/common/http';

      import {AppRoutingModule} from './app-routing.module';
      import {AppComponent} from './app.component';

      @NgModule({
        declarations: [
          AppComponent
        ],
        imports: [
          BrowserModule,
          AppRoutingModule,
          HttpClientModule
        ],
        providers: [],
        bootstrap: [AppComponent]
      })
      export class AppModule {}

## Setup Angular to use a proxy
* We create a new file *client/proxy.conf.json* with the content below. Every http call to an url beginning with "*/api/...*" will be sent to the server "http://localhost:5000" adding the url path "*/...*" because of the *pathRewrite*.

      {
        "/api": {
          "target": "http://localhost:5000",
          "secure": false,
          "pathRewrite": {
            "^/api": ""
          }
        }
      }

* Now we change our *npm start* script in *package.json* to use our *proxy.conf.json* file

      "start": "ng serve --proxy-config proxy.conf.json",

* Change the http call in *app.component.ts* to user our "*/api*" proxy definition (no protocol and host part in the url):

      this.http.get<LogisticSystemList>('/api/logistic-systems')

* Stop the client (*Ctrl-C*) in the terminal window and restart the client with *npm start*

* Now we see the successful call logged in the browsers console:

    ![](https://github.com/spmka/training/blob/master/doc/images/first-http-call.jpg)

## Documentation Links:
* https://angular.io/guide/lifecycle-hooks#lifecycle-sequence
* https://angular.io/guide/build#proxying-to-a-backend-server
* https://angular.io/guide/http
* https://en.wikipedia.org/wiki/Cross-origin_resource_sharing
* [Jake Archibald - The Event Loop](https://www.youtube.com/watch?v=cCOL7MC4Pl0)
* https://2sk10.csb.app