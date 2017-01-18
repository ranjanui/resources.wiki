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

## Task that are useful
### Jshint on save
* npm install --save-dev gulp-jshint jshint-stylish
  **jshint-stylish**: reporter for jshint to make the output nicely formatted and color coded

* Creating Gulp file
```
/* File: gulpfile.js */

// grab our packages
var gulp   = require('gulp'),
    jshint = require('gulp-jshint');

// define the default task and add the watch task to it
gulp.task('default', ['watch']);

// configure the jshint task
gulp.task('jshint', function() {
  return gulp.src('source/javascript/**/*.js')
    .pipe(jshint())
    .pipe(jshint.reporter('jshint-stylish'));
});

// configure which files to watch and what tasks to use on file changes
gulp.task('watch', function() {
  gulp.watch('source/javascript/**/*.js', ['jshint']);
});
```


### glup-webserver // gulp webserver
* npm install --save-dev gulp-webserver
* 

### gulp-connect // gulp webserver [ref](https://code.tutsplus.com/tutorials/gulp-as-a-development-web-server--cms-20903)
* npm install --save-dev gulp-connect
* gulp file for running gulp connect
```
var gulp = require('gulp'),
  connect = require('gulp-connect');
 
gulp.task('webserver', function() {
  connect.server();
});
 
gulp.task('default', ['webserver']);
```

* with live reload supprt
```
gulp.task('webserver', function() {
  connect.server({
    livereload: true
  });
});
```


### Browsersync with gulp
Used 
* npm install browser-sync gulp --save-dev
* gulpfile.js
```
// Static Server + watching scss/html files
gulp.task('serve', ['sass'], function() {

    browserSync.init({
        server: "./app"
    });

    gulp.watch("app/scss/*.scss", ['sass']);
    gulp.watch("app/*.html").on('change', browserSync.reload);
});
```
