## Content
* We enable the chrome animation tools
* We do some fun animations
* We use css variables
* we install ngx charts
* We create a first chart on our dashboard
* We create a component for log entries

## Animations
* Enable the chrome animation tools

    ![](https://github.com/spmka/training/blob/master/doc/images/chrome-animation-tools.jpg)

* We animate the appearance of our app in *app.component.scss*

      :host {
        --animation-duration: 600ms;
        --animation-timing-funtion: ease-in-out;

        display: block;
        padding: 10px;

        animation-name: appear-from-top;
        animation-duration: var(--animation-duration);
        animation-timing-function: var(--animation-timing-funtion);
        animation-delay: 0;
        animation-fill-mode: forwards;
        opacity: 0;
      }

      button {
        animation-name: appear-from-left;
        animation-duration: var(--animation-duration);
        animation-timing-function: var(--animation-timing-funtion);
        animation-delay: 0;
        animation-fill-mode: forwards;
        opacity: 0;
        transform: translateX(-200px);

        ~ button {
          margin-left: 10px;
        }
      }

      .active-route {
        filter: saturate(200%);
      }

      @keyframes appear-from-top {
        0% {
          opacity: 0;
          transform: translateY(-100%);
        }
        100% {
          opacity: 1;
          transform: translateY(0%);
        }
      }

      @keyframes appear-from-left {
        0% {
          opacity: 0;
          transform: translateX(-200px);
        }
        80% {
          opacity: 0.8;
          transform: translateX(10px);
        }
        100% {
          opacity: 1;
          transform: translateX(0%);
        }
      }

* Because we want to reuse the animations we move them to *src/app/styles/animations.scss* and import that file in *app.component.scss* via:

      @import 'styles/animations.scss';

* We also import the animations file into *dashboard.component.scss* and use it there for our mat-cards

      @import '../styles/animations.scss';

      mat-card {
        margin-bottom: 10px;
        max-width: 300px;
        animation-name: appear-from-left;
        animation-duration: 500ms;
        animation-delay: 0;
        animation-timing-function: ease-in-out;
        animation-fill-mode: forwards;
        opacity: 0;
        transform: translateX(-100%);
      }

## Install ngx charts
* Open a terminal window in VSCode
* cd into the client directory
* Run the command "*npm install --save @swimlane/ngx-charts*"
* Run the command "*npm install --save ng2-charts chart.js*"

## Install ngx echarts
* Run the commands "*npm install --save echarts ngx-echarts*" and "*npm install --save-dev @types/echarts*"

## Documentation Links:
* https://css-tricks.com/almanac/properties/a/animation/
* https://www.w3schools.com/cssref/playit.asp?filename=playcss_animation-timing-function
* https://github.com/swimlane/ngx-charts
* https://swimlane.gitbook.io/ngx-charts
* https://swimlane.github.io/ngx-charts
* https://xieziyu.github.io/ngx-echarts/#/home
* https://xieziyu.github.io/ngx-echarts/api-doc
