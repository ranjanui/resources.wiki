## Installing Gulp
* npm install gulp -g // install gulp globally
* npm install gulp --save-dev //install gulp locally
* npm install --save-dev gulp-util  // gulp util plugin

## Creating gulpfile.js
```
/* File: gulpfile.js */

// grab our gulp packages
var gulp  = require('gulp'),
    gutil = require('gulp-util');

// create a default task and just log a message
gulp.task('default', function() {
  return gutil.log('Gulp is running!')
});
```