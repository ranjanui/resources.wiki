* [Everything about Unit Testing](http://angular-tips.com/blog/categories/unit-test/)
* [testing directives](http://kadamwhite.github.io/talks/2013/angular-directive-testing/#/8)

## Why Test
* Tests are the best way to prevent software defects
* As features and codebases grow, manual QA becomes more expensive, time consuming, and error prone.

## Karma
* Karma is a direct product of the Angularjs team
* preferred test runner for Angularjs
* It has option to test your code on various browsers and devices such as phones, tablets, and even a PS3 like the YouTube team.
* Karma also provides you options to replace Jasmine with other testing frameworks such as Mocha and QUnit or integrate with various continuous integration services like Jenkins, TravisCI, or CircleCI.
* Aside from the initial setup and configuration your typical interaction with Karma will be to run **karma start** in a terminal window

## Why Jasmine
* Jasmine is a behavior-driven development framework for testing JavaScript code that plays very well with Karma.
* Similar to Karma it is recommended testing framework within the AngularJS 
* Jasmine is also dependency free and doesn’t require a DOM.

## Karma Setup
* npm install -g karma-cli
* npm install **karma karma-jasmine jasmine-core karma-chrome-launcher** --save-dev
* npm install angular angular-ui-router angular-mocks --save-dev
* karma init //choose all default value



### Testing Services


