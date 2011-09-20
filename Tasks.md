* Build System
    * ignore goog.export in XTK while compiling application - in xtk-build do not ignore **(to be adressed later)**
    * finish up new python build architecture
        * subdirectory for sub scripts **(done - subdir called 'scripts')**
        * ignore _test etc. **(done - ignore test directory)**
        * find good name
        * compile should ignore *.deps **(done - list which contains patters to be ignored, can use that instead of getting rid of test)**
        * make a wiki page
    * update script and integrate with new build system **(merge in progress)**
    * write sample app with xtk-build (**done**)
* Core 
    * get rid of get* -> simple, short code **(done)**
    * use goog.isDefined etc., isPrototypeOf.. **(Daniel, did so on all new classes)**
    * fix all warnings after Build System merge **(Daniel)**
    * read about event/observers **(done, in branch eventfactory)**
    * opacity/transparency **using alpha channel of colors? did not work at first shot..**
* Objects
    * move X.color to Core/ **(done)**
    * introduce X.points, where also colors are stored for each coordinate **(done)**
         * during rendering: object color propagates down to point color **(done)**
* Visualization
    * ordered points for objects **(ordering done)**
        * realtionships between points? -> triangle/strip rendering **(done, it is possible to load a .stl file with triangle rendering by dragndrop using the webgl-testing2 branch)**
    * shader refactoring: shader sources in class, only have one class with vertex and fragment shader together **(done)**
        * dynamic attributes interfacing to the renderer **(not possible? how does the renderer know what to fill in.. I think the current solution is good)**
* Testings
    * being able to test all the potential use cases:
        * xtk without compilation
        * xtk compiled
* Interactor **(in progress, need to sit down and check it out together)**
    * convenience methods on camera
    * interactor which maps mousewheel, mousemove etc. to the camera methods
    * renderer hookup with interactor
* Add licence and copyright everywhere
* Clean up code - documentation, compilation, warnings, etc.

* FUTURE TASKS
    * have convenience classes like X.square, X.circle, X.ellipse, X.rectangle (using inheritance from X.object) to define geometric shapes f.e. X.circle with radius and center... etc.
    * add lightning? only scene lightning?
    * transparency is important..

