A documented website and database requirements for validation criteria will help provide a baseline for both validation and verification of functionality. The validation process cannot be completed without an established site requirements specification (see Requirement Section)

 1. Defect Prevention <p>
Website interface and database quality assurance needs to focus on preventing the introduction of defects into the site/database development process and not on trying to "test quality" after the site goes live. All testing is very limited in its ability to detect defects in code. The complexity of most website language options, and multiple standards, prevent testing of all possible environments with all possible combinations. All forms of development testing are a necessary activity at all levels. In all cases, testing is not sufficient to establish confidence that the website and database will be fit for its intended use. <p>
In order to establish that confidence, as the developers, we are going to use a mixture of methods and techniques to prevent and detect errors. Our method of testing will include the development environment (an application normally used by the average user), the language itself, and risks common to database environments. We will not be able to verify the user-end of the environment, but the database and website will be tested to assure best possible output.

 2. Classes of tests <p>
*Browser View Options:* Classes of testing will include an online testing service. Without the ability to setup all possible environments that a user might present to our server, an online automated testing service will help. The online service automatically captures full page screenshot images of the website in various browsers within various OS platforms. This option presents a preview of the website design in browsers with or without Flash, Java and JavaScript to provide possible user views. One service is known as browser-screenshots Browsershots. It is a tremendously widespread option that provides screenshots of your website within minutes of a request. This will allow us to test from the user’s point of view on different browsers and systems. <p>
![Test Suite](https://cloud.githubusercontent.com/assets/12008786/10328314/ced34666-6c67-11e5-9ac4-063579155436.PNG) <p>
*Web Page Validator:* A validator is a software program provided by w3schools to check a website against the web standards defined during the testing. Before starting the testing, the user can select the standard that were used for coding. When a validator is used to check HTML, XHTML or CSS documents, the service returns a list of errors found, according to the chosen standard. It also provides an option to show the error with corrections. It is a requirement to validate all web pages before publishing and deploying them. <br>
http://www.w3schools.com/html/demo_html.asp <p>
*Data load testing tool:* HammerDB is an open source database load testing and benchmarking tool for Oracle, SQL Server, TimesTen, PostgreSQL, Greenplum, Postgres Plus Advanced Server, MySQL,  Redis and Trafodion SQL on Hadoop. <br>
http://www.hammerdb.com/ <p>
*Performance QA Testing:* This site is trying to centralize efforts on performances QA testing: available hardware, available tools, and continuous benchmarking efforts of database systems. As the leader in PostgreSQL, it was created to allow members of the open source PostgreSQL community to have enterprise class hardware to test on before deployment. All testing within the open source community will include industry standard workloads: OLTP, DSS and BI. Other testing will be oriented to improve scalability and management of large data sets (loading, backups, restores, replication, etc). <br>
https://wiki.postgresql.org/wiki/Performance_QA_Testing <p>

 3. Expected software response <p>
Each of the testing modules will provide us with error descriptions and user perspective to provide a clear understanding of project development progress. Each testing phase is performed at all stages of development to prevent any undesirable feature in the end product. 
      * Land on an initial page
      * Show plays and their current rankings
      * Allow for reviews to be posted

 4. Performance requirements <p>
The server and database connections should be heavy enough to handle many requests at one time, as well as service them at a fast pace. Both of these will be handled with little delay to the user.
      * Requests to the server will be handled in under 4 seconds (not including the time to send the data over the internet).
      * Restrict data input to qualified data
      * Secure, not allowing SQL injection