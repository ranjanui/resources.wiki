### Installing Gulp
* npm install gulp -g // install gulp globally
* npm install gulp --save-dev //install gulp locally
* npm install --save-dev gulp-util  // gulp util plugin

### Creating gulpfile.js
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

### Starting Gulp file
* go to command prompt and type **gulp** and enter

### Gulp Top level function
The gulp api is incredibly light containing 4 top level functions.
* gulp.task
```
gulp.task('mytask', function() {
  //do stuff
});

gulp.task('dependenttask', ['mytask'], function() {
  //do stuff after 'mytask' is done.
});
```

* gulp.src: points to the files we want to use. It’s parameters are globs and an optional options object. It uses .pipe for chaining it’s output into other plugins.
```
gulp.task('copyHtml', function() {
  // copy any html files in source/ to public/
  gulp.src('source/*.html').pipe(gulp.dest('public'));
});
```

* gulp.dest: points to the output folder we want to write files to

* gulp.watch
```
gulp.watch('source/javascript/**/*.js', ['jshint']);
```