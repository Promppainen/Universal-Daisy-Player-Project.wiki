# Universal Daisy Player Project Quick installation guide 

version 1.0 

This guide is for Universal Daisy Player version 1.0

## What are the minimum requirements 

To serve Daisy 2.02 audio books you need

1. Apache server software  
2. Php workin in server implementation 
3. Daisy 2.02 audio books to serve for client computers and users 
4. Working Wan/internet or lan or localhost environment 
5. Universal Daisy Player project software installed and configured to work 

## What are the minimum requirements to read books served by universal Daisy player project 
1. The user needs a common html5 web browser 
2. javascript enabled in browser.  This is usually on by default 
3. For blind persons and visually impaired a screen reader software is recomended 

This version is tested to work with 

- Windows7 / firefox 
- Windows 7 / Google Chrome 
- Mac OS X / Safari 
- Apple IoS / Safari 

## How to install the Universal Daisy Player to serve daisy books?

Download source files from the project's 
[GitHub repository](https://github.com/Promppainen/Universal-Daisy-Player-Project).
From there you can download a zip package containing the project files or if you are using git you can clone the project's git repository with it.

Unzip if needed the package and place the contents of the src directory 
to  a directory on your server that is accessible from the Internet with web- browsers 
like /public_html/ directory in apache 

## Now may we ask where are your Daisy Books placed?

Daisy book structure may be placed in any directory 
on server that has web- paced http access. 
So you may put the Daisy book on your server like this
/public_html/book/ directory.

## How to configure Universal Daisy Player to work for me

You will notice that the source files include a file 
named ini.php. 
This file is the only file you need to edit  

In the ini.php file you may find for start 

1. variable that holds the path to daisy book directory 
2. Setting variable that allow or disallow client to change 
where browser looks for the daisy books. This is query string 
called ?bookdir=http:// like.
And you may enable or disable this feature 
3. Language  variable that currently can hold two basic languages 
english and finnish 

You may make your own language file by copying the original.  Save it with appropriate  name after you have changed the values of variables in the file
into desired  language. Add the file name of your new translation file  to 
ini.php variable.
You can look for more information in ini.php file.

## How to test  that it is working?

Go to the url where your universal daisy player project files 
are located by using a common HTML5 web- browser like firefox. 
Remember to add the test.php in path for example http://www.example.com/daisy/test.php 
Try playing your Daisy 2.02 book.
If the url was correct you should see 
web page with play stop etc buttons and a 
first chapter header.