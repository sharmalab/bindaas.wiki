Security Dashboard is a place where system-admins can go and limit access to API using group membership. It uses the RESTful interface provided by Rakshak to obtain group memberships and other relevant pieces of information about the users. 

The Security Dashboard is split into three tabs :

1.  Authorization Policies - Limit Access to API based on Groups
2.  Group Management - Create/Edit Groups and Add/Remove Members
3.  API-Key Management - Issue/Revoke API-Keys

Authorization Policies
----------------------

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="assets/images/6619330/6914056.png" class="confluence-embedded-image" width="500" /></span>

The Authorize Button is used to add groups to the authorized list. The
Revoke Button is used to remove groups from having access.

Group Management
----------------

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="assets/images/6619330/6914057.png" class="confluence-embedded-image" width="500" /></span>

The Group Management tab shows a list of existing groups. By clicking
the View/Edit Members button one can add remove users from that group.
On the other hand, if a group must be deleted it can be done using the
Delete Group button. The Add New Group button allows you to create a new
group.

API-Key Management
------------------

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="assets/images/6619330/6914058.png" class="confluence-embedded-image" width="500" /></span>

In order for anybody to access Bindaas API, they must have an API-Key.
It can be issued/revoked by the system-admin by using this feature. In
the search bar one can start typing the username of the user in LDAP
(against which Security Dashboard is configured. [more
details](http://imaging.cci.emory.edu/wiki/display/RAKSHAK/2.+Configuring+Security+Dashboard+to+use+Rakshak))
. The Generate API-Key and Revoke API-Key buttons are used to issue and
revoke API-Key of a particular user. The default life-time of an API-Key
is one year. 

Getting Started
---------------

The typical workflow for a system-administrator to authorize a new user
to use an API is as follows :

-   Enable Authentication and Authorization in Bindaas. This can be done
    from the administration link -
    <a href="http://localhost:8080/dashboard/administration" class="uri external-link">http://localhost:8080/dashboard/administration</a>.
-   Assign API-Keys - Make sure that the user has an API-Key. If not
    issue an API-Key to the user. 
-   Create Groups - Either create a new group or add the user to an
    existing group.
-   Authorize Group access to API - Using the Authorization Policies tab
    grant the group, of which the new user is a member of, access to the
    API
-   Verify - Try executing an API to which user should have access to
    using its API-Key.

 

 

 

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [Screen
Shot 2014-01-22 at 2.42.16 PM.png](attachments/6619330/6914056.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [Screen
Shot 2014-01-22 at 2.48.56 PM.png](attachments/6619330/6914057.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [Screen
Shot 2014-01-22 at 2.51.54 PM.png](attachments/6619330/6914058.png)
(image/png)  