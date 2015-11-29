## Introduction

In this course, you will create a single Cloud9 workspace named _cse322_ and use it for all your assignments.  The purpose of this assignment is to get started with this process by creating an HTML5 Cloud9 workspace and sharing it with me.

## Instructions

1. Create a free [Cloud9](http://c9.io/) account.
2. Create a Cloud9 workspace named __cse322__ using the HTML5 project type.  You will do all your work in this workspace for the remainder of the course.
3. Create a file named _index.html_ to serve as the home page for your site.  Include the following list in this file.
<pre>
&lt;h2>CSE 322 Assignments&lt;/h2>
&lt;ul>
&nbsp;&nbsp;&lt;li>&lt;a href="html/">html&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="css/">css&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="less/">less&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="bootstrap/">bootstrap&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="ajax/">ajax&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="ajax2/">ajax2&lt;/a>
&nbsp;&nbsp;&lt;li>&lt;a href="react/">react&lt;/a>
&lt;/ul>
</pre>
These links point to folders that contain work from subsequent assignments.
4. Share your workspace with me, so that I can evaluate your work through out the course.  My Cloud9 id is _csusbdt_. Make sure you give me read-write privileges.
5. Send me an email with a link to your workspace.  Write _cloud9 assignment_ in the subject line of the email.

## Issue

Toward the end of the Fall 2015 quarter, students were starting to get the following error message when trying to run their projects.

    sed: can't read /etc/php5/apache2/conf.d/20-xdebug.ini: No such file or directory
    Process exited with code: 2

I don't know how to fix this but I do know a work-around.  Open a terminal window and run the following command:

    apache2 -k start

The command runs correctly without reporting anything.

You'll need to know the url of your running application, so you should first run using the run button and then open the url that appears above the error message.  After this, then run the apache2 command given above to start the server.
