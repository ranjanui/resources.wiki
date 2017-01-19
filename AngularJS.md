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
 