First, find the container name of the bindaas instance:

**$ docker ps**

_CONTAINER ID        IMAGE                     COMMAND             CREATED             STATUS              PORTS                                            NAMES_

_332e0e1ebb63        pradeeban/bindaas:3.3.1   "sh run.sh"         5 minutes ago       Up 5 minutes        0.0.0.0:8080->8080/tcp, 0.0.0.0:9099->9099/tcp   bindaas-public_

Then, copy the h2 database to your host:

**$ docker cp [CONTAINER ID]:/root/bindaas/bin/bindaas.h2.db bindaas.h2.db**

For example,

**$ docker cp 332e:/root/bindaas/bin/bindaas.h2.db bindaas.h2.db**

The above command will copy the h2 database to your current directory.


Now move it to the bin directory of a fresh Bindaas installation in the host. 

You may choose to perform this action on another computer. Otherwise, you will probably need to stop the Bindaas container instance to to avoid port conflicts (unless you want to perform modifications to the Bindaas execution to start on different ports instead of 8080 and 9099).


Start the Bindaas instance in the host with the -console command, as below:

**$ java -Djava.net.preferIPv4Stack=true -Dpid=BINDAAS_INSTANCE -Xmx1024m -jar org.eclipse.osgi_3.10.100.v20150529-1857.jar -console**

From the Bindaas osgi console, enter the below command

**bindaas:audit:dump**

This will leave bindaas.log.csv in your bindaas/bin directory.