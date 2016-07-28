# Development guide.
This guide explain how to develop FarolAppsWeb on eclipse.

# Table of Contents
1. [Install Eclipse](#installEclipse)
2. [Import the project](#importProject)  
3. [Run developer server](#runServer)
4. [Important files](#importantFiles)  

## Install Eclipse. <a name="installEclipse"></a>  
The firts step is install eclipse.  
Download from: http://www.eclipse.org/downloads/  
Follow the next installation manual and install it: https://wiki.eclipse.org/Eclipse/Installation  

## Import the project.<a name="importProject"></a>  
Go to "File" -> "Import" in the open window select "Maven" and click on "Existing Maven Project", on next step choose the root directory (where the pom.xml of FarolAppsWeb project is located) and click finish.  
The project is imported.  
![Import_FarolAppsWeb_Maven_Project](images/development/import_maven.png "Import FarolAppsWeb Maven Project")

## Run developer server.<a name="runServer"></a>  
In this section will explain how to run the web application for development it.  
Navigate on project explorer "src" -> "main" -> "webapp" do right click on index.html and click on "Run as" -> "Run on Server".   
Choose your web java server.  
Recommended server (Download and extract it): [Apache Tomcat 8](http://tomcat.apache.org/download-80.cgi)  
![Run_on_server](images/development/run_on_server.png "Run on Server")  

Click on "Browse..." and go to the server folder, select it.  
![Select_the_server_folder](images/development/select_the_server_folder.png "Select Server folder")  

Add the project to "Configured" box and click finish.  
![Add_to_server_the_project](images/development/add_to_server_the_project.png "Add to the server the project")  

On Eclipse appear new tab with the URL for development, if you prefer you can put this URL on a browser.
For configure the tomcat server (for choose port or other options) visit the next webpage:  
http://tomcat.apache.org/tomcat-8.0-doc/config/index.html  

## Important files. <a name="importantFiles"></a>   
1. index.html:  
  Location: src/main/webapp/index.html  
  Entrypoint for this webpage and contains all HTML.    
2. gui.js:  
  Location: src/main/webapp/gui.js  
  This file contains the javascript that the web page use (Menu, maps, events, change views, etc...)  
3. form.js:  
  Location: src/main/webapp/resources/js/form.js  
  This file contains the javascript that the form use for update or create a farol.  
4. CSS Folder:  
  Location: src/main/webapp/resources/css/  
  This folder contains the follow important files: styles.css, dropDownMenu.css, animations.css, about.css.
  This files are all created styles for this web page.
5. Images Folder:  
  Location: src/main/webapp/resources/img/  
  This folder contains all images that the web page use.  

![Google](www.google.es)