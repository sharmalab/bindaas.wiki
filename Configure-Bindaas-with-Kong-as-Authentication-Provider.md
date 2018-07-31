You may disable the authentication of Bindaas in favor of leveraging an authentication mechanism provided by an external authentication provider such as an API gateway. Configure bin/bindaas.config.json as below:

>   "enableAuthentication": false,


When using an API gateway such as Kong, the apikey in the below query will rather be validated by the API gateway external to Bindaas, and not be Bindaas itself.

curl http://localhost:9099/services/test/mongo/query/find?apikey=4n6UBle6Jx5EpvvbqbASzD93pgjEZ6AM

Please note that kong uses the parameter "apikey" unlike Bindaas which uses "api_key". This parameter can differ between the different API gateways and authentication providers. Be aware.

Here we will look into configuring Kong using its Docker container as the authentication provider for Bindaas. This document uses Kong version 0.14.0-alpine, which is the current latest version of Kong.


## Configure Kong with Postgres and Apache DS

First get the kong-ldap repository:

$ git clone https://github.com/pradeeban/kong-ldap

Now run the buildRun script:

$ cd kong-ldap

$ sh buildRun.sh



## Configure Bindaas services with Kong

### Confirm your Bindaas service works just fine

$ curl http://localhost:9099/services/test/mongo/query/find

[{ "item" : "bulk" , "qty" : 1100.0},{ "item" : "bulk" , "qty" : 1100.0},{ "item" : "bulk" , "qty" : 1100.0 , "nu" : 1.0}]


Please note the Kong Admin API consist of the HTTP port of 8001 where the user API consists of the port 8000.

To create something using the Admin API, we will use the port 8001, whereas we use the port 8000 to use something already created.

### Add your Bindaas Service using the Kong Admin API

$ curl -i -X POST \
  --url http://localhost:8001/services/ \
  --data 'name=find-service' \
  --data 'url=http://docker.for.mac.host.internal:9099/services/test/mongo/query/find'

HTTP/1.1 201 Created
Date: Tue, 31 Jul 2018 19:59:51 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
Access-Control-Allow-Origin: *
Server: kong/0.14.0
Content-Length: 309

{"host":"docker.for.mac.host.internal","created_at":1533067191,"connect_timeout":60000,"id":"965c3b89-cba6-4de4-b8af-dc81f8a9c05d","protocol":"http","name":"find-service","read_timeout":60000,"port":9099,"path":"\/services\/test\/mongo\/query\/find","updated_at":1533067191,"retries":5,"write_timeout":60000}



Note that above we are using docker.for.mac.host.internal since we are accessing localhost in the host, from the docker container of Kong.



### Add a Route for the Service

$ curl -i -X POST \
  --url http://localhost:8001/services/find-service/routes \
  --data 'hosts[]=find-service.com'


HTTP/1.1 201 Created
Date: Tue, 31 Jul 2018 20:00:13 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
Access-Control-Allow-Origin: *
Server: kong/0.14.0
Content-Length: 295

{"created_at":1533067213,"strip_path":true,"hosts":["find-service.com"],"preserve_host":false,"regex_priority":0,"updated_at":1533067213,"paths":null,"service":{"id":"965c3b89-cba6-4de4-b8af-dc81f8a9c05d"},"methods":null,"protocols":["http","https"],"id":"3bd042f9-6020-4a9d-a394-63d2fab63ea4"}


### Forward your requests through Kong

$ curl -i -X GET \
  --url http://localhost:8000/ \
  --header 'Host: find-service.com'

  HTTP/1.1 200 OK
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive
Access-Control-Allow-Origin: *
Bindaas-version: 3.0.6
Date: Tue, 31 Jul 2018 20:00:37 GMT
metadata: {}
responseTime: 1
tags: []
Vendor: CCI Emory University
Server: Jetty(8.1.7.v20120910)
X-Kong-Upstream-Latency: 6
X-Kong-Proxy-Latency: 52
Via: kong/0.14.0

[{ "item" : "bulk" , "qty" : 1100.0},{ "item" : "bulk" , "qty" : 1100.0},{ "item" : "bulk" , "qty" : 1100.0 , "nu" : 1.0}]



### Configure the key-auth plugin for the Service with Kong

$ curl -i -X POST \
  --url http://localhost:8001/services/find-service/plugins/ \
  --data 'name=key-auth'

  HTTP/1.1 201 Created
Date: Tue, 31 Jul 2018 20:02:56 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
Access-Control-Allow-Origin: *
Server: kong/0.14.0
Content-Length: 276

{"created_at":1533067377000,"config":{"key_in_body":false,"run_on_preflight":true,"anonymous":"","hide_credentials":false,"key_names":["apikey"]},"id":"13e71371-013a-4d9f-af96-17bd3a55537b","enabled":true,"service_id":"965c3b89-cba6-4de4-b8af-dc81f8a9c05d","name":"key-auth"}



### Verify that the plugin is properly configured

$ curl -i -X GET \
  --url http://localhost:8000/ \
  --header 'Host: find-service.com'

  HTTP/1.1 401 Unauthorized
Date: Tue, 31 Jul 2018 20:03:46 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
WWW-Authenticate: Key realm="kong"
Server: kong/0.14.0
Content-Length: 41

{"message":"No API key found in request"}


As you can see, now the call to the API fails when no apikey was given.


### Create a Consumer through the RESTful API

HTTP/1.1 201 Created
Date: Tue, 31 Jul 2018 20:04:51 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
Access-Control-Allow-Origin: *
Server: kong/0.14.0
Content-Length: 106

{"custom_id":null,"created_at":1533067491,"username":"Jason","id":"2e4f255f-8430-4acd-af3c-34657ca6de28"}


### Provision key credentials for your Consumer

$ curl -i -X POST \
  --url http://localhost:8001/consumers/Jason/key-auth/ \
  --data 'key=ThisIsMyNEWWWKeyeee'


  HTTP/1.1 201 Created
Date: Tue, 31 Jul 2018 20:05:59 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
Access-Control-Allow-Origin: *
Server: kong/0.14.0
Content-Length: 154

{"id":"37297873-3ff4-4ea3-89b6-8853845c366a","created_at":1533067560000,"key":"ThisIsMyNEWWWKeyeee","consumer_id":"2e4f255f-8430-4acd-af3c-34657ca6de28"}


### Verify that your Consumer credentials are valid

$ curl -i -X GET \
  --url http://localhost:8000 \
  --header "Host: find-service.com" \
  --header "apikey: ThisIsMyNEWWWKeyeee"

HTTP/1.1 200 OK
Content-Type: application/json
Transfer-Encoding: chunked
Connection: keep-alive
Access-Control-Allow-Origin: *
Bindaas-version: 3.0.6
Date: Tue, 31 Jul 2018 20:11:25 GMT
metadata: {}
responseTime: 0
tags: []
Vendor: CCI Emory University
Server: Jetty(8.1.7.v20120910)
X-Kong-Upstream-Latency: 5
X-Kong-Proxy-Latency: 35
Via: kong/0.14.0

[{ "item" : "bulk" , "qty" : 1100.0},{ "item" : "bulk" , "qty" : 1100.0},{ "item" : "bulk" , "qty" : 1100.0 , "nu" : 1.0}]






## LDAP Configuration



## Enable the Kong LDAP plugin on a route

$ curl -X POST http://localhost:8001/routes/{3bd042f9-6020-4a9d-a394-63d2fab63ea4}/plugins \
    --data "name=ldap-auth"  \
    --data "config.hide_credentials=true" \
    --data "config.ldap_host=lion.bmi.emory.edu" \
    --data "config.ldap_port=389" \
    --data "config.start_tls=false" \
    --data "config.base_dn=dc=example,dc=com" \
    --data "config.verify_ldap_host=false" \
    --data "config.attribute=cn" \
    --data "config.cache_ttl=60" \
    --data "config.header_type=ldap"

{"created_at":1533068443000,"config":{"header_type":"ldap","timeout":10000,"keepalive":60000,"hide_credentials":true,"ldap_host":"ldap.example.com","ldap_port":389,"start_tls":false,"verify_ldap_host":false,"cache_ttl":60,"anonymous":"","attribute":"cn","base_dn":"dc=example,dc=com"},"id":"07fb6ac8-744d-404b-9b62-bd952a5de3f6","enabled":true,"route_id":"3bd042f9-6020-4a9d-a394-63d2fab63ea4","name":"ldap-auth"}


Please note above we have replaced the {route_id} in the below command with a route_id (id of a route) that we created before for our service.

Also config.ldap_host is set to lion.bmi.emory.edu, as in our Kong-ldap container command:

$ docker run --hostname lion.bmi.emory.edu --name kong-ldap -d  -p 389:10389 openmicroscopy/apacheds


$ curl -X POST http://localhost:8001/routes/{route_id}/plugins \
    --data "name=ldap-auth"  \
    --data "config.hide_credentials=true" \
    --data "config.ldap_host=ldap.example.com" \
    --data "config.ldap_port=389" \
    --data "config.start_tls=false" \
    --data "config.base_dn=dc=example,dc=com" \
    --data "config.verify_ldap_host=false" \
    --data "config.attribute=cn" \
    --data "config.cache_ttl=60" \
    --data "config.header_type=ldap"



