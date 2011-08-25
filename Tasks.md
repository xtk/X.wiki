* Build System
    * ignore goog.export in XTK while compiling application - in xtk-build do not ignore
    * finish up new python build architecture
        * subdirectory for sub scripts **(done - subdir called 'scripts')**
        * ignore _test etc. **(done - ignore test directory)**
        * find good name
        * compile should ignore *.deps **(done - list which contains patters to be ignored, can use that instead of getting rid of test)**
        * make a wiki page
    * update script and integrate with new build system
    * write sample app with xtk-build
* Core 
    * get rid of get* -> simple, short code **(Daniel, once Nicolas merged)**
    * use goog.isDefined etc., isPrototypeOf.. **(Daniel, once Nicolas merged)**
    * fix all warnings after Build System merge **(Daniel, once Nicolas merged)**
    * read about event/observers
* Objects
    * move X.color to Core/ **(Daniel, once Nicolas merged)**
    * introduce X.points, where also colors are stored for each coordinate **(Daniel, once Nicolas merged)**
         * during rendering: object color propagates down to point color **(Daniel, once Nicolas merged)**
* Visualization
    * ordered points for objects? realtionships between points? -> triangle/strip rendering
    * shader refactoring: shader sources in class, only have one class with vertex and fragment shader together
        * dynamic attributes interfacing to the renderer


