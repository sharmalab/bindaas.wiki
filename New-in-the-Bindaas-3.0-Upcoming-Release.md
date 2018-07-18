Bindaas-3 provides a set of features and bug fixes to Bindaas-2.x.


1) Enhancements to the Bindaas Mongo provider 
_______________________________________________

1.1) Supports to updates.

1.2) Supports to various queries:

$regex, $exists, $sort, $distinct, and tested support for other operators such as $ge.

1.3) Improvements in the front-end.

1.4) Support execution of the POST/PUT queries with validation - upgraded the CSV validation to the latest version and exploited the validation feature available since Mongo 3.6 for JSON validation.

1.5) Ensuring the expired and revoked/deleted user API keys are removed from the Google Cache to avoid them being functional beyond their validity.

1.6) Updated mongo and java driver to the latest version.

1.7) Tested to confirm that persistent connection issues do not exist in the latest Mongo connector.



2) Improved the build system entirely based on a single Maven root pom file
____________________________________________________________________________

Now it is just one step to build: mvn clean install from the root directory!

Also, one step to start developing Bindaas: Just open the pom.xml from your favorite IDE, as a project.



3) Additional tests to the MySQL, Mongo, and Drill providers
____________________________________________________________