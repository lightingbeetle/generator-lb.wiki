# Integration guide with LB Light

## 1. Copy (from Light to generator project)
Icons:
```
app/icon/icomoon -> app/icons/
```
Images:
```
app/images/(150x150.gif,300x300.gif,favicon.png) -> app/images/
```
Scripts:
```
app/scripts/light.js -> app/scripts/
app/scripts/plugins/* -> app/scripts/plugins/
```
Styles:
```
app/styles/* -> app/styles/ (rename style.scss to main.scss or overwrite default main.scss)
```

Views:
```
app/views/light -> app/views/light
```

## 2. Edit Light template
In `app/views/light/templates/layout.jade` edit:  
* In head
```
...
//- build:css({.tmp,app}) /styles/main-light.min.css -->
// bower:css
// endbower
link(rel="stylesheet", href="/styles/main.css")
link(rel="stylesheet", href="/styles/light.css")
//- endbuild -->

script(type='text/javascript', src='/scripts/plugins/modernizr.js')
...
```
* In footer
```
...
//- build:js(./app/) /scripts/vendor-light.min.js -->
// bower:js
// endbower
script(type="text/javascript", src="/scripts/plugins/custom-scrollbar/jquery.mCustomScrollbar.js")
script(type='text/javascript', src='/scripts/plugins/prettify/prettify.js')
script(type='text/javascript', src='/scripts/plugins/customselect/dist/js/bootstrap-select.js')
//- endbuild -->
  
//- build:js(./app/) /scripts/light.min.js -->
script(type='text/javascript', src='/scripts/light.js')
script(type='text/javascript', src='/scripts/main.js')
//- endbuild -->
...
```

## 3. Change `gulp/config.js`
  1. run `npm install jade --save-dev`  
  2. Add `var _jade = require('jade');` next to other required modules  
  3. Add custom Jade filter and  
    
    ```
    _jade.filters.code = function( block ) {
      return block
        .replace( /&/g, '&amp;'  )
        .replace( /</g, '&lt;'   )
        .replace( />/g, '&gt;'   )
        .replace( /"/g, '&quot;' )
        .replace( /#/g, '&#35;'  )
        .replace( /\\/g, '\\\\'  );
        // .replace( /\n/g, '\\n'   );
    };
    ```
  4. Replace templates config (remove `languages` property if multilanguage mode is not in use)  
    
    ```
    // Templates task config
    module.exports.templates = {
      languages: languages,
      src: path.join(app, views, '*.jade'),
      srcBuild: path.join(tmp, 'jade/*.jade'),
      dest: tmp,
      destBuild: path.join(dist),
      srcLight: path.join(app, views, 'light/*.jade'),
      destLight: path.join(tmp, 'light'),
      srcLightBuild: path.join(tmp, 'jade/light/*.jade'),
      destLightBuild: path.join(dist, 'light'),
      cfg: {
        jade: _jade,
        pretty: true,
        compileDebug: true
      }
    };
    ```
  5. Replace wiredep config
  
  ```
  // Wiredep task config
  module.exports.wiredep = {
    sass: {
      src: path.join(app, styles, '/*.scss'),
      dest: path.join(app, styles),
      cfg: {
        ignorePath: '',
        overides: {}
      }
    },
    jade: {
      src: path.join(app, views, '/layouts/*.jade'),
      srcLight: path.join(app, views, 'light', 'templates/*.jade'),
      dest: path.join(app, views, '/layouts/'),
      destLight: path.join(app, views, 'light', 'templates/'),
      cfg: {
        exclude: ['modernizr'],
        ignorePath: '../../',
        overides: {}
      }
    } 
  };
  ```
  6. Make templatesData `src` array and add this as item  
    ```
    path.join(app, views, 'light', data, '/**/*.json')
    ```
    
## 4. Edit gulp/tasks/template.js
  * Without multilanguage support
    1. Add `templates:before` task  
      ```
      gulp.task('templates:before', false, ['templates:prepareData', 'useref'], function() {
        var src = build.isBuild() ? config.jade.srcLightBuild : config.templates.srcLight;
        var dest = build.isBuild() ? config.jade.destLightBuild : config.templates.destLight;
        
        return gulp.src(src)
          .pipe(plumber(handleError))
          .pipe(data(function() {
          return JSON.parse(fs.readFileSync(config.templatesData.dataPath));
        }))
        .pipe(jade(config.jade.cfg))
        .pipe(gulp.dest(dest));
        
      });
      ```
    2. Change templates task definition  
      ```
      gulp.task('templates', 'Compile Jade templates', ['templates:before'], function() { ... });
      ```
  * With multilanguage support
    1. Replace `return merge(languages);` with:
    ```
    var srcLight = build.isBuild() ? config.templates.srcLightBuild : config.templates.srcLight;
    var destLight = build.isBuild() ? config.templates.destLightBuild : config.templates.destLight;
    
    var styleguide = gulp.src(srcLight)
      .pipe(plumber(handleError))
      .pipe(data(function() {
        return JSON.parse(fs.readFileSync(config.templatesData.dataPath));
      }))
      .pipe(jade(config.templates.cfg))
      .pipe(gulp.dest(destLight));
    
    var merged = merge(languages);
    merged.add(styleguide);
    return merged;
    ```

## 5. Edit `gulp/tasks/wiredep.js`  
  1. Add `wiredep:light:jade` task  
  
    ```
    // Inject bower components to jade
    gulp.task('wiredep:light:jade', 'Inject Bower dependencies to Jade', function() {
      return gulp.src(config.wiredep.jade.srcLight)
        .pipe(plumber(handleError))
        .pipe(wiredep(config.wiredep.jade.cfg))
        .pipe(gulp.dest(config.wiredep.jade.destLight));
    });
    ```
  2. Call `wiredep:light:jade` in `wiredep` task  `gulp.task('wiredep', 'Inject Bower dependencies', ['wiredep:sass','wiredep:jade', 'wiredep:light:jade']);`