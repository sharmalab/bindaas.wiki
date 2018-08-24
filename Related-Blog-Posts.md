This page provides a listed archive of Bindaas blog posts. please note some of these posts may have been outdated.



# Configuring Jetty for handling heavy server load

Jetty can be configured to handle the server load more efficiently by
changing the default ThreadPool queue size as shown below:

Edit the following
file <a href="https://bitbucket.org/BMI/bindaas/src/9fc8b289987da11581b8f76f837556478ca53956/source/projects/core/bindaas-commons-cxf-wrapper/src/edu/emory/cci/bindaas/commons/cxf/ResourceScanner.java?at=master#cl-96" class="uri external-link">https://bitbucket.org/BMI/bindaas/src/9fc8b289987da11581b8f76f837556478ca53956/source/projects/core/bindaas-commons-cxf-wrapper/src/edu/emory/cci/bindaas/commons/cxf/ResourceScanner.java?at=master#cl-96</a>

``` theme:
package edu.emory.cci.bindaas.commons.cxf;
.....
.....
public class ResourceScanner implements ServiceListener , EventHandler {
 
    private synchronized void  addResource(ServiceReference<?> srf)
    {
        Object serviceObj = bundleContext.getService(srf);
        String name = (String) srf.getProperty(JAX_RS_SERVICE_NAME);
        if(serviceObj!=null && name!=null && !resourceContexts.containsKey(name))
        {
            try {
                 
                String publishAddress = (String) srf.getProperty(JAX_RS_SERVICE_ADDRESS);
                 
                Long serviceId =  (Long) srf.getProperty("service.id");
                @SuppressWarnings("unchecked")
                List<RequestHandler> listOfRequestHandlers = (List<RequestHandler>) srf.getProperty(JAX_RS_PROVIDER);
                @SuppressWarnings("unchecked")
                List<Interceptor<? extends Message>> listOfPhaseInInterceptors = (List<Interceptor<? extends Message>>) srf.getProperty(JAX_RS_IN_INTERCEPTOR);
                @SuppressWarnings("unchecked")
                List<Interceptor<? extends Message>> listOfPhaseOutInterceptors = (List<Interceptor<? extends Message>>) srf.getProperty(JAX_RS_OUT_INTERCEPTOR);
                 
                JAXRSServerFactoryBean sf = new JAXRSServerFactoryBean();
                sf.setAddress(publishAddress);
                sf.setServiceBeanObjects(serviceObj);
                 
                if(listOfPhaseInInterceptors!=null)
                    sf.setInInterceptors(listOfPhaseInInterceptors);
                 
                if(listOfPhaseOutInterceptors!=null)
                    sf.setOutInterceptors(listOfPhaseOutInterceptors);
                 
                if(listOfRequestHandlers!=null)
                    sf.setProviders(listOfRequestHandlers);
                 
                Server server = sf.create();
                 
                /** New Code Begin **/
                org.eclipse.jetty.server.Server jettyServer = org.eclipse.jetty.server.Server.class.cast(server);
                jettyServer.getThreadPool.setMinThreads(MIN_THREADS);
                jettyServer.getThreadPool.setMaxThreads(MAX_THREADS);
                /** New Code Ends **/
                ResourceContext resourceContext = new ResourceContext();
                resourceContext.setBundleId(srf.getBundle().getBundleId());
                resourceContext.setServer(server);
                resourceContext.setEndpointUrl(publishAddress);
                resourceContext.setServerStarted(new Date());
                resourceContext.setServiceId(serviceId);
                resourceContext.setName(name);
                resourceContexts.put(name, resourceContext);
                log.info(String.format("Started service [%s] at [%s]", name , publishAddress));
            }
            catch(Exception e)
            {
                log.error("Failed to start the endpoint" , e);
            }
        }
        else
        {
            log.warn("Service not available from Reference. Cannot create ResourceContext");
        }
    }
    
```

MIN_THREADS and MAX_THREADS should be chosen appropriately. For more
details
read <a href="http://wiki.eclipse.org/Jetty/Howto/High_Load#Load_Generation_for_Load_Testing" class="uri external-link">http://wiki.eclipse.org/Jetty/Howto/High_Load#Load_Generation_for_Load_Testing</a>

[Edit](/wiki/pages/editblogpost.action?pageId=6619385)


# OAuth Vs OpenID - What, Why and When?
I see a blatant misconception, confusion and lack of understanding of
the two widely used open standards for web: OAuth and OpenID, that I
am compelled to write this blog and hopefully clear some doubts. 

What is OpenID?
----------------

Taken directly from the official
<a href="http://openid.net/get-an-openid/what-is-openid/" class="external-link">OpenID website</a>

> OpenID allows you to use an existing account to sign in to multiple
> websites, without needing to create new passwords.
>
> With OpenID, your password is only given to your identity provider,
> and that provider then confirms your identity to the websites you
> visit. Other than your provider, no website ever sees your password,
> so you don’t need to worry about an unscrupulous or insecure website
> compromising your identity

 

###### Why invent OpenID?

Have you ever decided not to use the services on a website just because
they were asking you to create a profile, choose a username and
password, validate your email, and so on? Well, you are not alone.
Creating thousands and accounts and remembering username/password on
each of them is a nightmare, not just from manageability perspective but
also from security. Most users will end up choosing the same
username/password for each account. So when one of their accounts gets
hacked it is easy enough for attacker to hack other accounts. Even for
the websites, managing user accounts introduces a lot of overhead. Not
only they must allocate resources for managing user data but also ensure
their passwords are stored securely. It seems like going through a lot
of trouble, considering that most websites are only interested in basic
user information such as their first name, last name , date of birth and
email address - something that can be easily inferred from user's
profile on social website such as Google,Yahoo,etc.

OpenID is a win-win for everybody. Users can use their existing accounts
without sharing their password with third-party websites. They can
choose what information they would like to share. The websites don't
manage user accounts, they don't have to validate email addresses and
can  concentrate on the business purpose they are serving.

###### How does it work?

Let's assume your OpenID provider is Google.

<span
class="confluence-embedded-file-wrapper"><img src="https://developers.google.com/google-apps/sso/openid_workflow_vertical.gif" class="confluence-embedded-image confluence-external-resource" /></span>

> This consists of the following steps.
>
>                  1. The web application asks the end user to log in by
> offering a set of log-in options, including Google Apps accounts.  
>                  2. The user selects to sign in using a Google Apps
> account.  
>                  3. The web application performs discovery as defined
> in the documentation to find the location of the XRDS document.  
>                  4. Google returns an XRDS document, which contains the
> Google Apps (hosted) domain endpoint address.  
>                  5. The web application sends a login authentication
> request (optionally with OAuth parameters) to the provided endpoint
> address.  
>                  6. This action redirects the user to a Google Apps
> account Federated Login page.  
>                  7. The user signs into their Google Apps account.
> Google Apps then displays a confirmation page and asks the user to
> confirm or reject a set of authentication requests by the web
> application. If the web application is using OpenID+OAuth, the user is
> also asked to approve access to a specific set of Google Apps
> services.  
> Note: In some circumstances, the login step or the approval step (or
> both) may be skipped.
>
>                  8. If the user approves the authentication, Google
> returns the user to the web application and supplies a persistent,
> opaque identifier that the application can use to recognize the user.
> For OpenID+OAuth, an authorized request token is also returned.  
>                  9. The web application uses the Google-supplied
> identifier to recognize the user and allow access to application
> features and data. For OpenID+OAuth, the web application uses the
> request token to continue the OAuth sequence (at step 7) and gain
> access to the user's Google Apps services.

 

Although this workflow is somewhat Google specific but the same applies
for any other OpenID provider.

What is OAuth?
--------------

OAuth is an open standard for authorization. It allows *client
applications* to request access to *resources* hosted on a *resource
server* on behalf of *resource owners*.With regards to OAuth it is
important to understand following roles:

**Resource**

A resource can be anything from user information, pictures,files,
services, etc.**  
**

**Resource Server**

The server hosting resources that are owned by the user and protected by
OAuth.

**Resource Owner**

Typically the user of an application who owns the resources. He is the
one who can grant access to client application for accessing his
resources.

**Client App**

An application making API request to the resource server to access
user's resources.

**Authorization Server**

The server responsible for authentication the user and granting client
application privilege(token) to access resource server if approved by
the user

 

#### OAuth is best explained with an example:

I am assuming you already have a Facebook account , and if not let's
just pretend you have one. All information that you put there , your
profile information, your pictures, your post belong to you. You own
your data. Facebook also lets you set privacy rules allowing you to
decide who you want to share your information with. Hence, you are the
resource owner and Facebook is your resource server.

Now, if I was developing a social application, say FriendSight, that
provides users with unique insights about their friends, I would need
access to user's data from Facebook. In doing so I face following
challenges :

-   How do I get user's data from Facebook  without asking for their
    Facebook credentials?
-   How can I expect users to trust my application with their
    information?
-   How does Facebook know I am an application that should be trusted?

OAuth2 addresses each of the concerns mentioned above. If I implemented
OAuth2 in my application , the flow of my application would be as
follows :

**<span class="underline">Step 1: Register FriendSight with
Facebook</span>**

First, I need to register my application with Facebook by filling up a
form and providing some basic information, more importantly the URL
where it needs to redirect users in the login process. Once I register
successfully, Facebook will issue a <span
style="color: rgb(0,0,128);">cleint id</span> and <span
style="color: rgb(0,0,128);">client secret</span> for my application.
This piece of information is required to identify client applications to
the authorization servers.

**<span class="underline">Step 2 : Seek user's permission to access
their Facebook account</span>**

**<span class="underline">  
</span>**



Users are not required to hand over their Facebook credentials<span
style="font-size: 10.0pt;line-height: 13.0pt;">. Instead, they will be
redirected to Facebook's website where they will see a familiar login
window</span>


<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

In this example, Facebook is both the Authorization Server as well as
the Resource Server. In real word though they can be different. OAuth
does not describe how both of them should communicate with each other,
leaving the choice of implementation to the developers.

 

**<span class="underline">Step 3:  After successfully login in, the user
is asked to authorize FriendSight</span>**



The user can choose what information he wants to allow. He can be sure
that only that much information and no more will be provided by Facebook
to Client App.

 

**<span class="underline">Step 4: User is redirected back to
FriendSight</span>**

**<span class="underline">  
</span>**

Behind the scenes, FriendSight has obtained an authorization token from
Facebook. This token encapsulates all permissions user has granted which
will let it communicate with Facebook API

 

When to use what ?
------------------

 If you are considering using one of these technology in your
application your decision should be based on the use-case. The following
table describes some of the usage scenarios :

 

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th>Usecase</th>
<th>OpenID</th>
<th>OAuth2.0</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>I want to provide federated login in my application. I only need access to basic</p>
<p>profile information such as name, dob and email address</p></td>
<td>Yes</td>
<td><p>Yes. Although its meant for authorization, in the process user also gets authenticated.</p>
<p>The role of Resource Server is diminished in this use-case.</p></td>
</tr>
<tr class="even">
<td><p>I want to provide federated login in my application but I don't want to spend too much</p>
<p>time and effort trying to figure out the technology. Also, I don't expect to register my application with</p>
<p>the Authorization Server.</p></td>
<td>Yes</td>
<td><p>Not recommended. OAuth2 requires Client App to register themselves with the Authorization Server. However, some Authorization Server may choose to accept anonymous Client Apps request</p></td>
</tr>
<tr class="odd">
<td><p>I want to access user's data hosted on a remote server. The user should be able to delegate proper access</p>
<p>to my application.</p></td>
<td>No</td>
<td>Yes</td>
</tr>
</tbody>
</table>

 

Conclusion
----------

Comparing OAuth and OpenID is like comparing Apples with Oranges. They
both serve very different purpose. One is for authentication whereas the
other is for authorization. One is no more or less secure than the
other. Which technology should you use is a question best answered by
keeping in mind the usage scenario, complexity of the system and most
importantly the technology supported by the Identity Providers or
Authorization Servers.



# Comparison of Security Techniques for RESTful Services

There are a lot of standards for describing how security should be
performed for SOAP based web-services but none when it comes to REST.
Due to the lack of common standard , the developers building RESTful
services are tasked with researching ways of securing them. There
are plethora of options available , some more appealing than others and
it is easy to get confused while choosing the right approach suited for
your use-case. This blog post aims to provide a comparison of these
techniques, their pros and cons and their applicability.

#### HTTP Basic Authentication

This is the most straightforward way of securing a REST service. The
user credentials are supplied with each request in the "Authorization"
header. The credential "username/password" is encoded and embedded in
the HTTP header. Since it is encoded and not encrypted , for meaningful
security the request should go over a secure channel using SSL.

 

###### Pros

-   Simple and easy to implement.

###### Cons

-   Must be used with SSL for meaningful security.
-   Must provide username/password with each request. Requires handling
    of naked user credentials.
-   No support for federated access using protocols such as
    Shibboleth,SSO, OpenID ,etc.

#### Adapting WS-Trust/Security to work with REST

WS-Trust/Security describes how federated authentication should be
performed in web-services. A Security Token Service(STS) is responsible
for issuing,validating and revoking security tokens for a  client
application. The client must first obtain a token from STS before
requesting the web-service. STS issues a security token (SAML) after
validating the client credentials. This time sensitive token is
presented by the client with each request to the web-service. The
web-service validates this token by making a call to the STS. After
receiving a positive response from the STS , the request is processed.
The security token is embedded in the SOAP message header. 

The same model can be applied to work with REST. One thing to remember
though is that with REST services there are always two classes of
consumers : software programs and humans with web-browsers. If software
programs are the only consumers of your REST services then this way of
authentication can work just like with SOAP based services. But with
humans this approach is not very friendly i.e it is not practical to
assume that a human will manually authenticate himself to a STS , obtain
a security token and present it to the web-service every time he wishes
to use it.

 

###### Pros

-   Consistent Standards based approach to secure web-service be it SOAP
    or REST.
-   Federated Access with STS.
-   Doesn't require handling of user credentials.

###### Cons

-   Setup requires deploying a separate Security Token Service
    configured against an Identity Provider
-   Significant overhead involved in obtaining/validating token with
    each request.

#### API Keys

In this technique a unique API key is generated for each user. This key
has a limited lifetime during which it is associated with the user and
his permissions to access the service. Typically a user shall sign-up
for an API-key to access the service. The system-admin reviewing the
application may decide to accept or reject the applicant , and assign
permissions if accepted. The key is valid until it expires.

It is possible to incorporate a federated access , by letting users
sign-up for the key using their institution's credential with
 Shibboleth , SSO or OpenID and then assigning them a unique key. This
decoupling ensures that users need to use their own credential while
accessing the RESTful services , and relieving the services from
handling user credentials themselves.

###### Pros

-   Simple to implement
-   Works well with Shibboleth,SSO, OpenID and other protocols for
    federated authentication.
-   Low overhead
-   More scalable than the other techniques.

###### Cons

-   Requires out of band mechanism for generating and managing API keys.
    Perhaps using some sort of an user portal where they sign-up for a
    key and receive an email notification when their application is
    approved.

 

The best example of API keys in action is
<a href="http://docs.amazonwebservices.com/AmazonS3/latest/dev/RESTAuthentication.html" class="external-link">Amazon's S3 REST Security.</a>
They use a concept of secret-key( much like api-key) , linked to the
user's account, that is used to digitally sign each request(parameters)
and generate a code. This code is passed along with the API call. The
Amazon S3's server computes the code using the same secret-key and
request parameters. If they match request is accepted otherwise denied.


# MongoPACS on EC2 vs DICOM PACS

DICOM PACS Setup on EC2

 

Setup Amazon EC2 RDS — RDS Setup: User '**root**' Password:
'**password**' Database: **pacsdb** Security Group: **Same as EC2**

 

 

From EC2 instance:

    mysql -uroot -ppassword -h ashishpacs.c6yndonnachr.us-east-1.rds.amazonaws.com pacsdb

On MySQL

    mysql> CREATE USER 'dicom'@'%' IDENTIFIED BY 'password';

    mysql> grant all on pacsdb.* to 'dicom'@'%' identified by 'password';

    mysql> \q

Now on EC2:

    mysql -u dicom -ppassword -h ashishpacs.c6yndonnachr.us-east-1.rds.amazonaws.com pacsdb

    Provide this info to DCM4CHEE

 
