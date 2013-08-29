How to upload your homework with JavaScript Mode
------------------------------------------------

JavaScript mode in Processing is a nice magic trick that allows you to run a Processing sketch in a web browser. However, there are lots of reasons why it may not work from obvious ones like _no third party libraries_ to less obvious ones like _no functions with the same name as a variable_.  To make matters worse, some of Processing's 2.0 API is not implemented for JS.  Use JavaScript mode cautiously and don't let it get in the way of the important stuff like just making what you want to make.

Later in the semester, when you start building more complex Processing applications that involve hardware devices (such as arduino or a webcam) or code libraries, you will likely instead choose to simply document your Processing work in a blog post.  

## Step 1: Install JavaScript Mode

When you download Processing it does not come with JavaScript mode.  You have to add it.  Click on "Java" in the upper right and select "add mode".

[[http://itp.nyu.edu/~dts204/ICM/images/addmode.png]]

Then select "Install" for "JavaScript Mode"

[[http://itp.nyu.edu/~dts204/ICM/images/install-js.png]]


## Step 2: Write your Processing code and run your sketch in "standard" mode.

- Launch Processing
- Go to FILE --> NEW
- Go to FILE --> SAVE AS and pick a name for your sketch
- Write your code!
- Run your code!  Does it work?  If yes, move onto Step 3.

[[http://itp.nyu.edu/~dts204/ICM/images/run.png]]

## Step 3: Switch to JavaScript Mode

Find the button in the top right of your Processing window that says "Java".  Select this button and switch to "JavaScript"

[[http://itp.nyu.edu/~dts204/ICM/images/mode.png]]

Now when you run the sketch it will launch in a web browser.

[[http://itp.nyu.edu/~dts204/ICM/images/browser.png]]

Once you see it running in the browser, go to SKETCH --> SHOW SKETCH FOLDER (or &#8984;K for short)

There, you will notice you have a folder called "web-export".  It should have 3 files in it.

[[http://itp.nyu.edu/~dts204/ICM/images/applet_js.png]]

- sketch_name.pde -- this is your Processing source code!
- index.html -- this is the HTML file that displays the Processing sketch (using an HTML5 canvas) in the browser
- processing.js -- this is the secret Javascript file that knows how to translate your Processing code into javascript

Once this is completed you can move onto step 4 and upload the three files to the ITP server

## Step 3.  FTP your file to a server (these instructions are for the ITP server, but you can use your own of course)

* You need some FTP software.  A nice option is [[http://cyberduck.ch/ | Cyberduck]]. Other options are [[http://rsug.itd.umich.edu/software/fugu/ | FUGU]], Fetch (available for free from: [[http://www.nyu.edu/its/software/]]), or  [[http://ftp.ssh.com/pub/ssh/ |SSH Secure Shell]](windows)
* Here is the info you will need to enter (screenshot is from Cyberduck)
** Select SFTP (SSH File Transfer Protocol)
** Server: stu.itp.nyu.edu
** Username: your netid
** Password: your password
* Once connected follow these steps
** Go into directory "public_html"
** Create a new folder FILE --> NEW FOLDER (&#8679;&#8984;N), called perhaps "ICM"
** Create a new folder inside ICM, called perhaps "week1"
** Drag the files from "applet_js" into "week1"

http://itp.nyu.edu/~dts204/ICM/images/cyberduck2.png

----
!! Step 4: Test the sketch and link from the class wiki

* Go to your URL: [=http://itp.nyu.edu/~netid/ICM/week1 =]  (address is case specific)
* For an example, see mine here: [[http://itp.nyu.edu/~dts204/icm2011/week1/]]

----
!! Step 5: Enter the link on the class wiki

* Go to main ICM page: http://itp.nyu.edu/ICM/
* Find homework link for your class
* click on the login link and enter your netid and password
* click on "Edit" link
* Edit the page, entering the URL path of the applet we just made, the format is:

[=*[[http://itp.nyu.edu/~netid/whatever/you/did/ | Your Name]] your comments if you have any.=]

*Don't forget to CLICK SAVE!!!!

----
! Alternate methods!
* If for some reason your sketch doesn't work in Javascript mode (this could be due to any number of reasons, please e-mail the ICM google group if you are running into trouble), you can "export" from standard mode to a Java applet and upload that instead.
* WIth a Java applet, you can also use [[http://openprocessing.org/]]
* You can also export to application and post that for download
* You can always document your work with video, screenshots, written text, etc. and post a link to a blog post
