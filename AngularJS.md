# Filter
* Filters format the value of an expression for display to the user
* can be used in template, controller & service
* Angular have inbuilt directive apart from that we can create custom directive
* API - $filterProvider
* Syntax:
  ``{{ expression | filter }}``
  ``{{ expression | filter1 | filter2... }}``
  ``{{ expression | filter: argument1: argument2... }}``

* In templates, filters are only executed when their inputs have changed.
* you can also use filter in controller, service and directives
### built-in template:
* **filter** select a subset of items of array and return new array
eg: 



# Directive
* [Understanding Scope inside directive](http://www.infragistics.com/community/blogs/dhananjay_kumar/archive/2015/06/11/understanding-scopes-in-angularjs-custom-directives.aspx)
* Directives are markers on a DOM element (such as an attribute, element name, comment or CSS class) that tell AngularJS's HTML compiler ($compile) to attach a specified behavior to that DOM element, or even to transform the DOM element and its children.
* AngularJS provide huge list of built-in directives, as well as we can also create custom directives
* list of built-in directives:
  - ng-app, ng-bind, ng-model, ng-class, 
  - ng-controller
  - ng-show
  - ng-hide
  - ng-if etc

*  As Element matches a selector in css, similarly element matches directives when it comes with directive
* **Normalization** It normalizes an element's tag and attribute name to determine which elements match which directives.
  - two step process:
  a> delimit x- or data- 
  b> dash-delimited format --> camelCase
  eg: <div data-my-directive></div> --> myDirective

* **Directive Types**: $compile can match directives based on element names, attributes, class names, as well as comments.
```
<my-dir></my-dir>
<span my-dir="exp"></span>
<!-- directive: my-dir exp -->
<span class="my-dir: exp;"></span>
```
### Creating Directive
* link function runs only once.
* Api for registering directive: **module.directive** , similar to controller directive are registered on module
  it takes two argument: first- directive name, second- a factory function
  ```
  angular.module('myModule')
    .directive('myDirective', function(){
       return {
          template: 'Name: {{customer.name}}'
       }
    })
  ```
* properties of return object:
  - **template**: ``<div>Some text goes here</div>``
  - **templateUrl**: "path-to-template/template.html"
    templateUrl can be a function that returns url of the template to be loaded, it takes two parameter first - the element on which directive was called, second- attr object associated with element
    eg:
    ```
    <div ng-controller="Controller">
      <div my-customer type="name"></div>
      <div my-customer type="address"></div>
   </div>

  angular.module('docsTemplateUrlDirective', [])
    .controller('Controller', ['$scope', function($scope) {
      $scope.customer = {
        name: 'Naomi',
        address: '1600 Amphitheatre'
      };
    }])
    .directive('myCustomer', function() {
      return {
        templateUrl: function(elem, attr) {
          return 'customer-' + attr.type + '.html';
        }
      };
    });
    ```
  - **restrict**: 'A' //A - attribute, E - Element, C - Comment, M - Comment
    by default when we create directive it is restrict to Element or attribute, for creating a directive using class we need to use restrict eg: restrict: 'AEC'
  
  - scope: {} // it will isolate the directive scope, useful for building reusable directive
  we can also pass data to directive with isolated scope using scope attribute
  eg: 
  ```
    index.html:
    <div ng-controller="Controller">
      <my-customer info="naomi"></my-customer>
      <my-customer info="vojta"></my-customer>
    </div>
    
    template.html:
    Name: {{customerInfo.name}} Address: {{customerInfo.address}}

    app.js
   angular.module('docsIsolationExample', [])
   .controller('Controller', ['$scope', function($scope) {
     $scope.naomi = { name: 'Naomi', address: '1600 Amphitheatre' };
     $scope.vojta = { name: 'Vojta', address: '3456 Somewhere Else' };
   }])
   .directive('myCustomer', function() {
     return {
       restrict: 'E',
       scope: {
         customerInfo: '=info'    //customerInfo(for directive), info(template) 
       },
       templateUrl: 'template.html'
     };
   });
  ```  
  = for 

  - link: function(){ // some function definition } //directive that require dom manupulation use link function, used to register dom listener and to update dom, executed after template has been cloned
    link function signature: 
    ```
    link: function(scope, element, attrs, controller, transcludeFn){
       
    }
    scope: angular scope object
    element: jqlite wrapped element that matches this directive
    attrs: hash object of key-value pair of normalized attributes name with their value
    controller: directive required controller instance or it's own controller if any
    transcludeFn:  
    ```
   similar to controller we can inject dependencies to directives
   Register an event using - element.on('eventName', function(){})
   Clean up directive: element.on('$destroy', ...)
   element.on('mousedown', function(){

   })

  - transclude: true //
  <some-directive>
     some value inside
  </some-directive>
  if we want to display the data inside this directive you have to use transclude: true
  
  inside directive:
  ``template: "<div>This is some directive</div>**<div ng-transclude></div>**"``

  