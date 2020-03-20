## Content
* We setup our Angular app to use http calls
* We create a first http request to our server -- This will not work because of [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)
* We create a proxy configuration to access our server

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

## Documentation links:
* https://angular.io/guide/http
* https://en.wikipedia.org/wiki/Cross-origin_resource_sharing