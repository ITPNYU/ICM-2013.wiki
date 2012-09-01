## Introduction to Computational Media Syllabus
### Daniel Shiffman
* Tuesday, 12:05pm - 3:00pm, Room 50
* daniel.shiffman@nyu.edu
* [Office Hours sign up](https://itp.nYu.edu/inwiKi/signUp/shiFfman)
* [General icm page](http://itp.nyu.edu/VARwIki/SyllabUs/icm-ALL-F12): includes links to helpful resources, work from other sections, and instructions on how to upload your homework.
* [Homework wiki](http://itp.nyU.edu/varwIki/classWork/homeWORk-ShiffMan-icm-F12): This is where you post links to your weekly assignments
* [Main Processing page](http://prOcessing.org/)
* [book: www.learningprocessing.com](http://www.learningprocessing.com)
* [Other Processing books available](http://ProcesSing.org/learning/books/)
* [Processing site tutorials](http://www.pRocessing.org/learning/)

###Week 1 -- Introduction and Drawing -- Sep 4
* Why are we here? What is computational media?  What is programming? What is it good for? What kinds of programming languages are there?
* Algorithmic Thinking
* What is Processing?  Why Processing?
* Server-side vs. client programming
* Things made with Processing: [[ClassWork/ProcessingLinks]]
* Drawing with numbers
 *  Coordinate Systems
 *  Shapes
 *  Color
* Code
 *  Processing reference
 *  Running your application
 *  Exporting: applet, application, android, javascript
* Watch
 *  Casey Reas [Eyeo 2012 talk](https://vimeo.Com/45851523) on Chance Operations
* Related Reading
 *  Chapters 1-2 from [Learning processing](http://www.learnIngprocesSing.com).
 *  Chapters 1-3 from [Getting started with processing](http://my.safaribooksonline.com/9781449379827?portal=oreilly&cid=Orm-cat-Readnow-9781449379827)
* Downloading Processing
 *  Download Processing 2.0 (version and download links TBA): 
 *  This semester we are going to use Processing 2.0 (currently in version TBA).  The advantage of this is that this version of Processing includes Javascript mode, better support for video, and several other features.  The downside to using 2.0 is that it is new and will result in differences in the reference and examples on the Processing web site, as well as in the various Processing books.  Changes are documented on the [Processing wiki](http://wiki.pRocessing.Org/w/changes).  If you think you have found a bug or are confused by a syntax difference, send an e-mail to the google group.

* Homework
 *  Sign up for the ICM Google Group: [[https://groups.google.com/a/itp.nyu.edu/group/icm]]
 *  Create your own screen drawing: self-portrait, alien, monster, etc. Use only 2D primitive shapes – arc(), curve(), ellipse(), line(), point(), quad(), rect(), triangle() – and basic color functions – background(), colorMode(), fill(), noFill(), noStroke(), stroke().  Remember to use size() to specify the dimensions of your window.
 *  Post a link to the homework wiki: [[ClassWork/Homework-Shiffman-ICM-F12]].  Instructions for how to do so are here: [[ClassWork/Homework-upload-instructions]]
 *  Examples: [[http://www.learningprocessing.com/examples/]] -- take a look at Chapter 1 and 2 (3 if you are feeling ambitious).

###Week 2 -- Animation -- Sep 11
* The flow: code blocks, setup, draw, and events: [[http://www.learningprocessing.com/examples/chapter-3/]]
* Variation: mouseX,mouseY
* Variables: Declare, Initialize, Use: [[http://www.learningprocessing.com/examples/chapter-4/]]
* Random
* Transformations
* Related Reading
 *  Chapters 3-4 from Learning Processing.
 *  Chapters 4-5 from [Getting started with processing](http://my.safaribooksonline.com/9781449379827?portal=oreilly&cid=Orm-cat-Readnow-9781449379827)
* Homework
 *  Create a animated application. You can continue to elaborate on last week's assignment or you can design something new.  Use variables to change colors, grow and shrink your design, etc.  Start by working in pairs (according to the wiki: [[ClassWork/Homework-Shiffman-ICM-F11]]  You can post as a group or break off and complete the assignment individually.  

###Week 3 -- Interaction -- Sep 18
* Conditionals: [[http://www.learningprocessing.com/examples/chapter-5/]]
 *  If, else if, else
 *  Boolean variables
 *  Relational Operators, Logical Operators
 *  Buttons, rollovers, switches
* Loops: [[http://www.learningprocessing.com/examples/chapter-6/]]
 *  while
 *  for
* Related Reading
 *  Chapters 5-6 from Learning Processing.
 *  Chapters 4-5 from [Getting started with processing](http://my.safaribooksonline.com/9781449379827?portal=oreilly&cid=Orm-cat-Readnow-9781449379827)
* Homework
 *  Use mouse and keyboard input to create an interactive drawing.  Use the new pairs (according to the wiki: [[ClassWork/Homework-Shiffman-ICM-F11]]).  You can post as a group or break off and complete the assignment individually.  

###Week 4 --  Functions & Objects: Part 1 --  Sep 25
* The Theory of Object Oriented Programming
* Functions: [[http://www.learningprocessing.com/examples/chapter-7/]]
 *  Re-usability
 *  Modularity
 *  Calling vs. Defining
 *  Parameter Passing
 *  Return types
 *  Recursion
  *  [Simple Fractal](http://www.learningprocessing.com/examples/chapter-13/example-13-8-recurSion/)
  *  [Branching fractal](http://www.learningprocessing.com/exercises/chapter-13/exercise-13-9-recurSion/)
 *  Event functions
  *  [MousePressed & keypressed](http://www.learningprocessing.com/examples/chapTer-3/examPle-3-5/)
* Intro to Objects
* Related Reading
 *  Chapters 7-8 from Learning Processing.
 *  Chapters 8-9 from [Getting started with processing](http://my.safaribooksonline.com/9781449379827?portal=oreilly&cid=Orm-cat-Readnow-9781449379827)
* Homework
 *  Re-organize the code of a previous assignment or example using functions and objects.  If you are inspired by the power of modularity, feel free to elaborate on the assignment.  Work individually or in pairs (no pairs will be assigned this week.)  Post results to the wiki: [[ClassWork/Homework-Shiffman-ICM-F11]]

###Week 5 -- Functions & Objects Part 2 --  Oct 2
* Objects: [[http://www.learningprocessing.com/examples/chapter-8/]]
 *  Principles and Theory (Encapsulation)
 *  How-to
 *  The Constructor!
 *  Objects talking to objects
* Related Reading
 *  Chapters 7-8 from Learning Processing.
 *  Chapters 8-9 from [Getting started with processing](http://my.safaribooksonline.com/9781449379827?portal=oreilly&cid=Orm-cat-Readnow-9781449379827)
* Homework
 *  Design a sketch in an object-oriented fashion.  Try to eliminate all code from the main tab (setup() and draw()) except for the core requirements (size(), background(), etc.) and calls to objects.

### No class Oct 9 -- FALL BREAK

###Week 6 -- Repetition and Reproduction: Oct 16
* Review loops: [[http://www.learningprocessing.com/examples/chapter-6/]]
* Arrays: [[http://www.learningprocessing.com/examples/chapter-9/]]
* A String is like an array of characters: [[http://processing.org/learning/text/]]
* What is an ArrayList?
* Related Reading
 *  Chapters 6 and 9, from Learning Processing.
 *  Chapter 10 from [Getting started with processing](http://my.safaribooksonline.com/9781449379827?portal=oreilly&cid=Orm-cat-Readnow-9781449379827)
* Homework
 *  Using arrays and loops, write a program that creates multiple instances of an object (feel free to use an object you developed previously or create something new).  

###Week 7 -- Pixels: Oct 23
* Images [[http://www.learningprocessing.com/examples/chapter-15]]
 *  Load and display
 *  Sequence
 *  Image Processing and the Pixel Array
* Video: [[http://www.learningprocessing.com/examples/chapter-16/]]
 *  Live video input
 *  Move playback
* Contributed Processing Libraries
 *  JMyron: [[http://webcamxtra.sourceforge.net/]]
 *  OpenCV: [[http://ubaa.net/shared/processing/opencv/]]
 *  BlobDetection: [[http://www.v3ga.net/processing/BlobDetection/]]
 *  CCV + TUIO: [[http://ccv.nuigroup.com/]], [[http://www.tuio.org/?processing]]
 *  The Kinect!
* Related reading:
 *  Learning Processing, Chapters 15-16
* Homework: Pixels Project
 *  Develop a project that uses images and pixels.  For this project you are required to document your work in a blog post in addition to creating the Processing sketch.
  *  A software mirror that colors a design according to live video pixels.
  *  more suggestions will go here. . .

###Week 8 -- Data.  Oct 30
* Pixel project presentations.  
* Basics of working with Strings
 *  Tutorial: [[http://processing.org/learning/text/]]
 *  [[http://www.learningprocessing.com/examples/chapter-17]]
* Loading external data
 *  local text files, CSV data
  *  [User input](http://www.learningprocessing.com/examples/chapter-18/exampLe-18-1/)
  *  [Graphing comma-separated numbers from a text file with loadstrings()](hTtp://www.learnIngprocessIng.com/exampleS/chaPter-18/examplE-18-2/)
  *  [Creating object from a text file](http://www.learningprocessing.com/exaMples/chaPter-18/examplE-18-3/)
 *  Saving
  *  [Loading and saving data to text file with savestrings()](http://www.leaRningprocessIng.com/exampleS/chaPter-18/examplE-18-5/)
  *  [Saving mouse coordinates with priNt wrIter](http://pRocessing.org/reference/PrintWriter.html)
 *  Loading from a URL
  *  [Word counts from project gutenberg](http://www.learningprocessing.com/eXamples/chapter-18/examplE-18-6/)
  *  [Character counts from project Gutenberg](http://www.learningprocessing.com/exercises/chapter-18/Exercise-18-10/)
 *  XML
  *  [Creating objects from data in local xml file](http://www.learningprocessing.cOM/Example-files/Chapter18/2011/example_18_9_xMlbubblES.zip)
  *  [Yahoo Weather xml](http://www.learningprocessing.com/example-files/chapter18/2011/example_18_5_siMpleweAther.ziP)
  *  [Yahoo Weather xml in an object](http://www.learningprocessing.com/example-files/chapter18/2011/example_18_5_weAthergraBBErobject.zip) (leads to threading)
 *  ITP CakeMix
  *  About CakeMix: [[https://github.com/runemadsen/Cakemix#readme]]
  *  Download Processing CakeMix library: [[http://www.learningprocessing.com/example-files/chapter18/2011/cakemix.zip]] (temporary location)
 *  Discussion of APIs and Databases
 *  Discussion about Threads
  *  [[http://wiki.processing.org/w/Threading]]
  *  secret thread() function
 *  Web security in JS mode, sandbox, etc.
* Chapter 17-18, Learning Processing (Chapter 18 is pretty out of date)
* Data / Text projects and resources
 *  [What is electronic writing](http://www.arras.net/brOwn_ewriTing/?page_Id=54)
 *  [Jer thorp](http://blog.blprNt.cOm/)
 *  [Zoe fraade-Blanar](http://www.binaryspaRk.cOm/currEnt/)
 *  [Flowing data](http://flowinGdata.coM/)
 *  [Visual Complexity](http://www.visualcomPlexity.com/vc/)
 *  [Adam Parrish](http://www.decontextuAlize.com/)
 *  [William burroughs cut-ups](http://Www.yoUTube.com/watch?v=6NU3Didqibw&Feature=reLated)
 *  [Brion Gysin's permutation poetry](http://www.yOutube.com/watch?v=26e4cnTuym8)
 *  [[http://turbulence.org/blog/2011/10/24/networked-art-10-projects-using-real-time-data/| 10 projects using real-time data]]
 *  [Visual thesaurus](http://www.visualThesaurus.com/)
 *  [Cabspotting](http://cabspotTing.org/)
 *  [World mapper](http://www.worldmApper.org/)
* Homework: Data Project
 *  Develop a project that uses an external data source.  For this project you are required to document your work in a blog post in addition to creating the Processing sketch.
  *  A visualization of weather data.
  *  more suggestions will go here. . .

###Week 9 -- Advanced Graphics: Nov 6
* P3D 
 *  translate, rotate, and scale
 *  3D shapes, vertices
 *  textures
 *  lighting
 *  opengl rendering tricks
 *  loading models
 *  PShape
 *  PShader
* Homework: Prepare a final project proposal.  Create a web page or blog post with title, description, sample imagery, diagrams, Processing code, etc.  Presentations will be split over the next three weeks. Check the wiki for assigned date (but feel free to switch these around).

###Week 10 --  Propose Final Projects -- Nov 13
* '''Proposal Schedule: [[ClassWork/Homework-Shiffman-ICM-F12]]'''

###Week 11 -- Bonus Topics -- Nov 20
* Fun with JavaScript!
* Fun with Android!
* Fun with Java!
 *  Import Statements, Processing libraries vs. Java libraries
 *  Javadocs [[http://java.sun.com/j2se/1.5.0/docs/api/]]
 *  A book: [[http://www.oreilly.com/catalog/hfjava/]]
* Example Java classes
 *  [ArrayList documentation](http://java.sun.com/j2se/1.4.2/Docs/api/javA/utiL/arrAylist.html), [ArrayList example](http://www.learningprocessing.com/examples/chapter-23/exaMple-23-2/)
 *  [Rectangle documentation](http://java.sun.com/j2se/1.5.0/docs/api/jaVa/awt/recTangle.html), [Rectangle example](http://www.learningprocessing.com/examples/chapter-23/example-23-3/)
 *  [ArrayList & rectangle](http://www.learningprocessing.com/examples/chaPter-23/examPle-23/)
* try/catch, exception/error handling
* Related Reading
 *  Chapters 22 and 23 from Learning Processing

###Week 12 -- Final Project Presentations, Nov 27
* Please add your link to your final project documentation here: [[ClassWork/Homework-Shiffman-ICM-F12]]

###Requirements
* You are required to attend all class meetings and submit all weekly assignments, a midterm, and a final project.

* Grading (pass/fail) will be based on a combination of factors:
 *  Attendance, participation in class discussion, and engagement in other students' projects (25%)
 *  Quality of weekly assignments and midterm (50%) 
 *  Final Project (25%)
 *  Personal progress; how much did you advance from your initial state in this class.