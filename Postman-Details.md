###  *1. We will be using the free option with Postman API testing.*
     *A. Current option is the Basic $ 0 per person, forever.*
     *B. Options: Basic includes all these awesome features! 
> 
Request builder
Response viewer
Request history
Collections
Collection Browser
Environments
Interceptor
Code snippet generator
Authentication helpers
OAuth 2
Sync your data
> 


***
1. Go to the site for postman(note you have to log on to general use gmail account, not used for anything but scripting for API testing).

2. account name is tententenreviews@gmail.com

3. Password I will provide via in person or email directly to you. 

4. Don't worry about the cost of the program and I can get the next option up if anyone desires to use the next plan option. It is about getting the testing done, not the cost.

5. Install Postman to your Chrome Browser. (https://chrome.google.com/webstore/category/apps) 

          1.  Search for Postman and Click on + add to Chrome Browser
          
          2.  postman Interceptor added it to your Chrome Browser
    
          3. postman launcher  added it to your Chrome Browser.

          4. postman REST Client Shortcut added it to your Chrome Browser.

          2. After installing it, Click on Launch App. 
          
https://onedrive.live.com/embed?cid=D942306B06784F0F&resid=D942306B06784F0F%2184946&authkey=AOQHZhtVGwLSHoY


# *Install Jenkins*

The next logical step is hooking up Postman with your build system. This is where Newman, Postman’s command line companion comes in. Think of Newman as Postman’s Collection Runner engine that sends API requests, receives the response and then runs your tests against the response.

In this tutorial, we are going to use Jenkins as an example. The same steps apply everywhere though. Jenkins is one of the most popular continuous integration servers available right now. Jenkins primary goal is to help you build and test software projects continuously. You can also monitor executions of externally-run jobs too.

Newman and Jenkins are a perfect match. Lets start setting this up. We are using Ubuntu as a target OS as in most cases your CI server would be running on a remote Linux machine.


Account information about jenkins site

A. Username:	mosesnijmeh

B. Email:	mosesnijmeh@yahoo.com

C. Full Name:	Moses Nijmeh

***


1. Go to the download and installation site.(https://jenkins-ci.org/)

2. On the right hand of the site, you will see the options for operating systems under the words
"Native packages". 

3. Select your operating system and ait for the download process to occur.

4. extract the jenkins-1.636.zip or jenkins-1.636.pkg based on your operating system.

5. Windows installation should be the normal process of selecting the default and installing options using setup.exe. 

6. Linux and Ubuntu please go to  https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu
and follow the instruction on installation of secondary accessory to postman. 

7.Install NodeJS and npm. Newman is written in NodeJS and we distribute the official copy through npm. 

8.  Follow the instructions for Linux to install nodejs and npm here: https://docs.npmjs.com/getting-started/installing-node

9. If you are running Windows or IOS  please visit https://nodejs.org/en/download/ to install the application for the javascript engine to assisting testing. 
 https://nodejs.org/en/

10. Windows installation and Mac IOS should not be too difficult to install on our system. Please use default setting and install as you would install all other programs. 

11. Go to https://www.getpostman.com/collections/11c20f4b32fc0719cc27 to get demo sample runs from Newman Collections.Note you have to have Postman running and open in the background. 

12. Jenkins exposes an interface at http://localhost:8080

13. After going to an open browser and typing http://localhost:8080 Create a new job by clicking on the “New Item” link on the left sidebar. Then select a “Freestyle Project” from the options shown. I am calling my project  TenTenTenreivews.com.

14. Add a build step in the project by clicking Build Now. The build step executes a Shell command.