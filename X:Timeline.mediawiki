__NOTOC__
This page shows the past and future milestones of the XTK project. A milestone is usually associated to a release cut of the toolkit and enables new functionality or provides maintenance updates.

It is always possible to use [[X:DevelopersHeadsUp|the bleeding edge of XTK]] for experiments but official releases should be the way-to-go for productive use.

== Release 4: 04/12/12 ==
''Release 4'' is planned for the 12th of April 2012.
==== Features ====
* add Scalar to each Vertex
** can be used for thresholding etc.
* Color Map support (mapping scalar values to colors) using 3D Slicer's or Freesurfer's bundled color maps
* Label Map support to overlay a loaded volume
* Freesurfer curvature file support - visualization in connection with a color map

== Release 3a: 03/20/12 ==
''Release 3a'' was a patch release to fix a bug which could provoke an end-less loop when interacting during the loading stage. The bug was discovered by the XTK developers and the patch release was cut on the 20th of March 2012.

== Release 3: 03/12/12 ==
''Release 3'' was released on the 12th of March 2012.
==== Features ====
* X.slice and X.volume classes to represent image/volume data
* .nrrd reading (Single DICOM files)
* Volume Rendering
* rendering statistics
* interactor callbacks to perform custom actions on interaction
* code cleanup by revising the exports (impacts size of library)
* tests submitted to CDash

== Release 2: 02/12/12 ==
''Release 2'' was cut on the 12th of February 2012.
==== Features ====
* Freesurfer mesh support
* advanced compilation to reduce the size of the library to 1/3
* vtk point data support (single points rather than triangles)
* code cleanup

== Release 1: 01/12/12 ==
''Release 1'' was the first official release of XTK on the 12th of January 2012. Beside being an actual ''release cut'' with exciting features, this release includes infrastructure to facilitate further development of the toolkit.
==== Features ====
* Open source hosted in a public [http://www.github.com github] repository
* The XTK Build system, providing:
** Continuous builds and testing on different platforms with support for Chrome, Firefox, Safari and Opera browsers - all monitored by [http://www.cdash.org CDash]
** A compiled ''xtk.js'' file which can be used with or without using the [http://code.google.com/closure/library/ Google Closure Library]
* Training material to get started with XTK
** Several lessons explaining XTK step-by-step
** Several demos showing more advanced use of XTK
* Ambient lighting
* Camera with mouse and keyboard interactor
* Integration of the Constructive Solid Geometry (CSG) library supporting Boolean operations like union and intersection on meshes
* Primitive X.object types: cubes, spheres, cylinders using CSG
* X.object support for textures
* X.object support for global transforms with convenience methods to rotate and translate
* Native reading of binary TrackVis (.trk) files
* Native reading of ascii VTK (.vtk) files
* Native reading of ascii STL (.stl) files
* Object Picking
* X.object caption property which shows a tooltip on hovering over an object
* Asynchronous loading with optional progress bar
* Support for animations using standard Javascript functionality (setInterval..)

== Release 0 ==
The ''Release 0'' was the pre-release [[X:DevelopersHeadsUp|bleeding edge version]] of XTK, ''closed-source'' until Release 1, and only available to collaborators or sponsors.
