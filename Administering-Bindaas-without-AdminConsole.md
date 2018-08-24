It is possible to administer Bindaas without the AdminConsole UI. A UI, however, makes it very easy to manage a Bindaas instance and create APIs. In some production environment, it may be required to deploy Bindaas
services and stand-alone piece without the AdminConsole. This article
describes the role of various configuration files and how they can be
changed to configure Bindaas.

-   <span class="TOCOutline">1</span> [Removing AdminConsole from
    standard distribution](#AdministeringBindaaswithoutAdminConsole-RemovingAdminConsolefromstandarddistribution)
-   <span class="TOCOutline">2</span> [Removing Security
    Dashboard](#AdministeringBindaaswithoutAdminConsole-RemovingSecurityDashboard)
-   <span class="TOCOutline">3</span> [Changing AdminConsole Default
    Port](#AdministeringBindaaswithoutAdminConsole-ChangingAdminConsoleDefaultPort)
-   <span class="TOCOutline">4</span> [Changing Middleware(service)
    Default
    Host/Port](#AdministeringBindaaswithoutAdminConsole-ChangingMiddleware(service)DefaultHost/Port)
-   <span class="TOCOutline">5</span> [Enable/Disable
    Authentication](#AdministeringBindaaswithoutAdminConsole-Enable/DisableAuthentication)
-   <span class="TOCOutline">6</span> [Enable/Disable
    Authorization](#AdministeringBindaaswithoutAdminConsole-Enable/DisableAuthorization)
-   <span class="TOCOutline">7</span> [Enable/Disable
    Audit](#AdministeringBindaaswithoutAdminConsole-Enable/DisableAudit)
-   <span class="TOCOutline">8</span> [Changing Authorization
    Provider](#AdministeringBindaaswithoutAdminConsole-ChangingAuthorizationProvider)
-   <span class="TOCOutline">9</span> [Changing Audit Provider ( Not
    recommended
    )](#AdministeringBindaaswithoutAdminConsole-ChangingAuditProvider(Notrecommended))
-   <span class="TOCOutline">10</span> [Changing Default Admin Password
    for
    AdminConsole](#AdministeringBindaaswithoutAdminConsole-ChangingDefaultAdminPasswordforAdminConsole)
-   <span class="TOCOutline">11</span> [Configuring
    Mail](#AdministeringBindaaswithoutAdminConsole-ConfiguringMail)
-   <span class="TOCOutline">12</span> [Configuring Pseudo STS
    API](#AdministeringBindaaswithoutAdminConsole-ConfiguringPseudoSTSAPI)
-   <span class="TOCOutline">13</span> [Configuring Trusted
    Applications](#AdministeringBindaaswithoutAdminConsole-ConfiguringTrustedApplications)
-   <span class="TOCOutline">14</span> [Configuring Security Dashboard
    to use
    Rakshak](#AdministeringBindaaswithoutAdminConsole-ConfiguringSecurityDashboardtouseRakshak)
-   <span class="TOCOutline">15</span> [Exporting Audit Logs as CSV from
    OSGi
    Console](#AdministeringBindaaswithoutAdminConsole-ExportingAuditLogsasCSVfromOSGiConsole)
-   <span class="TOCOutline">16</span> [Purging Audit
    Logs](#AdministeringBindaaswithoutAdminConsole-PurgingAuditLogs)
-   <span class="TOCOutline">17</span> [Purging All API-Keys, Audit
    other persistent
    information](#AdministeringBindaaswithoutAdminConsole-PurgingAllAPI-Keys,Auditotherpersistentinformation)

Removing AdminConsole from the standard distribution<a name="AdministeringBindaaswithoutAdminConsole-RemovingAdminConsolefromstandarddistribution"></a>
--------------------------------------------------

Delete the <span
style="color: rgb(0,0,255);">`bindaas-web-console-0.0.1.jar`</span> from
the `$BINDAAS_HOME/bundles/system` directory and restart Bindaas.

``` theme:
$ cd $BINDAAS_HOME/bundles/system
$ rm bindaas-web-console-0.0.1.jar
```

Removing Security Dashboard<a name="AdministeringBindaaswithoutAdminConsole-RemovingSecurityDashboard"></a>
---------------------------

Delete the <span
style="color: rgb(0,0,255);">`security-dashboard-0.0.1.jar`</span> from
the `$BINDAAS_HOME/bundles/system` directory and restart Bindaas.

``` theme:
$ cd $BINDAAS_HOME/bundles/system
$ rm security-dashboard-0.0.1.jar
```

Changing AdminConsole Default Port<a name="AdministeringBindaaswithoutAdminConsole-ChangingAdminConsoleDefaultPort"></a>
----------------------------------

Edit the `config.ini` located under `$BINDAAS_HOME/bin/configuration`
directory and change the following property :

``` theme:
org.osgi.service.http.port=8081
```

Changing Middleware(service) Default Host/Port<a name="AdministeringBindaaswithoutAdminConsole-ChangingMiddleware(service)DefaultHost/Port"></a>
----------------------------------------------

Edit the bindaas.config.json file under $BINDAAS\_HOME/bin directory and
change following properties:

``` theme:
"host": "0.0.0.0"
"port": 9099
```

If you are using the Query Browser from the AdminConsole to interact
with the APIs you will also need to change the proxy URL as follows :

``` theme:
"proxyUrl": "http://myProxy.org" # This must correspond to the host and port set above 
```

Enable/Disable Authentication<a name="AdministeringBindaaswithoutAdminConsole-Enable/DisableAuthentication"></a>
-----------------------------

Edit the bindaas.config.json file under $BINDAAS\_HOME/bin directory and
change following properties:

``` theme:
"enableAuthentication": true
```

Enable/Disable Authorization<a name="AdministeringBindaaswithoutAdminConsole-Enable/DisableAuthorization"></a>
----------------------------

Edit the bindaas.config.json file under $BINDAAS\_HOME/bin directory and
change following properties :

``` theme:
"enableAuthorization": true
```

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

Authorization is only enabled if Authentication flag is set to true

Enable/Disable Audit<a name="AdministeringBindaaswithoutAdminConsole-Enable/DisableAudit"></a>
--------------------

Edit the bindaas.config.json file under $BINDAAS\_HOME/bin directory and
change following properties:

``` theme:
"enableAudit": true
```

Changing Authorization Provider<a name="AdministeringBindaaswithoutAdminConsole-ChangingAuthorizationProvider"></a>
-------------------------------

Edit the bindaas.config.json file under $BINDAAS\_HOME/bin directory and
change following properties :

``` theme:
"authorizationProviderClass": "edu.emory.cci.bindaas.security_dashboard.service.AuthorizationProviderImpl"
```

Changing Audit Provider (Not recommended)<a name="AdministeringBindaaswithoutAdminConsole-ChangingAuditProvider(Notrecommended)"></a>
-------------------------------------------

Edit the bindaas.config.json file under $BINDAAS_HOME/bin directory and
change following properties :

``` theme:
"auditProviderClass": "edu.emory.cci.bindaas.security.impl.DBAuditProvider"
```

Changing Default Admin Password for AdminConsole<a name="AdministeringBindaaswithoutAdminConsole-ChangingDefaultAdminPasswordforAdminConsole"></a>
------------------------------------------------

Edit the bindaas.authentication.properties file under $BINDAAS_HOME/bin
directory and add as many user/password as you like :

``` theme:
admin=password,
temp1=temp1,
UserA=PassA
```

Configuring Mail<a name="AdministeringBindaaswithoutAdminConsole-ConfiguringMail"></a>
----------------

The Mail service is used internally by Bindaas to send notifications(if
enabled) about new user enrollment. Hence, it is only relevant if
AdminConsole is installed. The mailService.properties file under
$BINDAAS\_HOME/bin directory can be edited to change default Mail
settings :

``` theme:
mail.smtp.starttls.enable=true
mail.smtp.port=587
password=passwd
mail.smtp.auth=true
mail.smtp.host=smtp.gmail.com
username=user@gmail.com
```

 

Configuring Pseudo STS API<a name="AdministeringBindaaswithoutAdminConsole-ConfiguringPseudoSTSAPI"></a>
--------------------------

The Psudeo STS provides two API : `issueToken` and `validateToken` 
<span style="color: rgb(0,0,0);">modeled after SecurityTokenService 1.0.
Using these RESTful operations, a third-party application/user can pass
their own credentials(username/password) in the HTTP Header of the
request. `bindaas-pseudo-sts.config.json` under $BINDAAS\_HOME/bin
directory can be used to change the default configurations as follows
:</span>

``` theme:
{
  "ldapProviderClass": "edu.emory.cci.bindaas.security.ldap.LDAPAuthenticationProvider",
  "defaultClientId": "external.org",
  "defaultLifespanOfKeysInSeconds": 3600
}
```

<span style="color: rgb(0,0,0);">  
</span>

<span style="color: rgb(0,0,0);">The LDAP against which Users are
authenticated can be configured
using `bindaas.authentication.ldap.properties` file located in the same
directory.</span>

``` theme:
ldap.url=ldap\://ad1.ccibmi.cci.emory.edu\:389
ldap.dn.pattern=cn\=%s,cn\=Users,dc\=ccibmi,dc\=cci,dc\=emory,dc\=edu
```

<span style="color: rgb(0,0,0);">  
</span>

Configuring Trusted Applications<a name="AdministeringBindaaswithoutAdminConsole-ConfiguringTrustedApplications"></a>
--------------------------------

Configuring Security Dashboard to use Rakshak<a name="AdministeringBindaaswithoutAdminConsole-ConfiguringSecurityDashboardtouseRakshak"></a>
---------------------------------------------


Security Dashboard in AIME/Bindaas by default is configured to use the
following Identity Service :

``` theme:
{
  "rakshakBaseUrl": "http://0.0.0.0:1111/securityTokenService/pure-ldap-service"
}
```

To change this, edit the
`$AIME_HOME/bin/security-dashboard.config.json` file and set the new
value for `rakshakBaseUrl`


Exporting Audit Logs as CSV from OSGi Console<a name="AdministeringBindaaswithoutAdminConsole-ExportingAuditLogsasCSVfromOSGiConsole"></a>
---------------------------------------------

Certain routine administration tasks can be performed using the OSGi
Console. Bindaas must be started with `-console` option in order to
launch the OSGi console.

``` theme:
$ java -Dpid=BINDAAS_INSTANCE -Xmx1024m -XX:MaxPermSize=384m -jar org.eclipse.osgi_3.8.2.v20130124-134944.jar -console
```

Run the following command to export Audit Logs to a csv file :

``` theme:
osgi > bindaas:audit:dump <<filename>>
```

&lt;&lt;filename&gt;&gt; is optional. If not specified a new file by the
name `bindaas.log.csv` is created. 

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

To get access to osgi console telnet to osgi console port that is
specified in the startup script

 

Purging Audit Logs<a name="AdministeringBindaaswithoutAdminConsole-PurgingAuditLogs"></a>
------------------

This operation will permanently delete all audit logs. On the OSGi
console execute the following command:

``` theme:
osgi > bindaas:audit:clean
```

Purging All API-Keys, Audit other persistent information<a name="AdministeringBindaaswithoutAdminConsole-PurgingAllAPI-Keys,Auditotherpersistentinformation"></a>
--------------------------------------------------------

All API-Keys, Audit logs and other persistent information are stored in
the H2 Database. If you delete the H2 files all persistent data will be
lost. The H2 files are stored in the `$BINDAAS_HOME/bin` directory :

``` theme:
*.db
```

 

 