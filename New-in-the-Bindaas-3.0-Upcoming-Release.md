Bindaas 3.0 provides a set of features and bug fixes to Bindaas-2.x.

### 1. Support for additional Mongo Queries
- [Support updates](https://github.com/sharmalab/bindaas/wiki/Updates-to-Mongo-Documents).
- [Support various queries:
$regex, $exists, $sort, $distinct, and tested support for other operators such as $ge](https://github.com/sharmalab/bindaas/wiki/Supports-to-additional-Find-Queries).
- Support execution of the POST/PUT queries with validation - upgraded the CSV validation to the latest version and exploited the validation feature available since Mongo 3.6 for JSON validation.


### 2. Enhancements to the Bindaas Mongo provider
- Improvements in the front-end.
- Ensuring the expired and revoked/deleted user API keys are removed from the Google Cache to avoid them being functional beyond their validity.
- Updated mongo and java driver to the latest version.
- Tested to confirm that persistent connection issues do not exist in the latest Mongo connector.

### 3. Improved the build system entirely based on a single Maven root pom file

Now it is just one step to build: mvn clean install from the root directory!
Also, one step to start developing Bindaas: Just open the pom.xml from your favorite IDE, as a project.

### 4. Additional tests to the MySQL, Mongo, and Drill providers