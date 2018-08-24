Leveraging Maven plugins, Bindaas offers easy integration with multiple IDEs
such as IntelliJ IDEA, Eclipse, and all the Java IDEs that support Maven projects.

 

 

<a href="http://1.bp.blogspot.com/-uL2_8Y5pD5U/U16O9qpyWTI/AAAAAAAABro/Vgtu0QIGe3Y/s1600/createProject.png" class="external-link"><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="https://1.bp.blogspot.com/-uL2_8Y5pD5U/U16O9qpyWTI/AAAAAAAABro/Vgtu0QIGe3Y/s1600/createProject.png" class="confluence-embedded-image confluence-external-resource" height="500" /></span></a>



 

Get the source code
-------------------

$ git clone
https://{user-name}@<a href="http://bitbucket.org/BMI/bindaas.git" class="external-link">bitbucket.org/BMI/bindaas.git</a>

$ cd bindaas



 

 Build the source code
----------------------

$ mvn clean install

 

The binaries directory consists of the Bindaas binary built from the
source as a .tar.gz archive.

$ cd binaries

 

Run Bindaas
-----------

Extract the relevant Bindaas binary distribution (either that is
downloaded as binary, or that is built from the source following step
1).

Change to the bin directory of the Bindaas distribution,

$ cd bin

$ ./startup.sh

 

This starts Bindaas using nohup. Logs could be found at log/bindaas.log.
You may stop the program later by running the shutdown.sh script.

 

If you rather like to have the logs in the foreground in the terminal
itself, instead of using the start up script, you may run the java
command directly.

 

$  java -Dpid=BINDAAS\_INSTANCE -Xmx1024m -jar
org.eclipse.osgi\_3.8.2.v20130124-134944.jar

 

Now, you may connect to the dashboard at
<a href="http://localhost:8080/dashboard/" class="uri external-link">http://localhost:8080/dashboard/</a>
using the user name and password, "admin", "password".

 

Make sure to have the trailing "/" at the end of URL as shown above.

 

Once you have created a project using the "Create Project" command, you
may define the data providers for the project at
http://localhost:8080/dashboard/workspace/{project_name}

 

You may choose a database such as a MySQL or MongoDB databases, or use
an HTTP provider.

 

Developing Bindaas
==================


Once you have built Bindaas with
Maven as explained above, just open the pom.xml of the root directory of
bindaas source through the IDE. This will open the entire source
hierarchy along with the dependencies properly loaded from the maven
repository. The entire project will be ready to develop with just one
click!
