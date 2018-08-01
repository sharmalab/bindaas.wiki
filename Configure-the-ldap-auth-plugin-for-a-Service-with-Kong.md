## LDAP Configuration

First, download and configure an LDAP such as [OpenDJ](https://github.com/sharmalab/bindaas/wiki/Configure-OpenDJ) or [Apache DS](https://github.com/sharmalab/bindaas/wiki/Configure-Apache-DS). In this page, we are using OpenDJ.

## Enable the Kong LDAP plugin on a route

$ curl -X POST http://localhost:8001/routes/72c124e9-f6bc-4c13-95b7-8d31e63aefdf/plugins --data "name=ldap-auth" --data "config.hide_credentials=true" --data "config.ldap_host=pradeebans-mbp.wireless.emory.edu" --data "config.ldap_port=10389" --data "config.start_tls=false" --data "config.base_dn=dc=example,dc=com" --data "config.verify_ldap_host=false" --data "config.attribute=cn" --data "config.cache_ttl=60" --data "config.header_type=ldap"

{"created_at":1533143284000,"config":{"header_type":"ldap","timeout":10000,"keepalive":60000,"hide_credentials":true,"ldap_host":"pradeebans-mbp.wireless.emory.edu","ldap_port":10389,"start_tls":false,"verify_ldap_host":false,"cache_ttl":60,"anonymous":"","attribute":"cn","base_dn":"dc=example,dc=com"},"id":"a12ade49-3398-4ee5-80fc-2962cba7b52d","enabled":true,"route_id":"72c124e9-f6bc-4c13-95b7-8d31e63aefdf","name":"ldap-auth"}

Please note above we have replaced the {route_id} in the below command with a route_id (id of a route) that we created before for our service.

Also, config.ldap_host is set to pradeebans-mbp.wireless.emory.edu the fully qualified hostname of the LDAP server and config.ldap_port to 10389, as we use the Apache DS installation in the host.


### Verify that the plugin is properly configured

$ curl -i -X GET --url http://localhost:8000/ --header 'Host: find-service.com'

HTTP/1.1 401 Unauthorized
Date: Wed, 01 Aug 2018 16:20:12 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
WWW-Authenticate: LDAP realm="kong"
Server: kong/0.14.0
Content-Length: 27

{"message":"Unauthorized"}


As you can see, now the call to the API fails when no authentication was given.


### Authenticate with an LDAP entry.


$ curl -i -X GET
--url http://localhost:8000
--header "Host: find-service.com"
--header "Authorization: ldap cmpzbWl0aDpySnNtaXRI"



Above, we retrieve the base64 encode of the username:password from a service such as https://www.base64encode.org/

Input: rjsmith:rJsmitH

Output: cmpzbWl0aDpySnNtaXRI

Here, the username and password are rjsmith and rJsmitH, respectively, as set from the LDAP (we did it by importing the sample ldif file during the configuration of OpenDJ).
