This tool maybe used to reset expiration date of an existing API-Key

 

Installation
------------

Download [api-key.jar.zip](https://github.com/sharmalab/bindaas/files/2316254/apikey.jar.zip) and retrieve api-key.jar from the zip. Now drop the api-key.jar into $BINDAAS\_HOME/bundles/pickup directory. 

Verify Installation
-------------------

Start Bindaas in console mode and execute following command

``` theme:
osgi> ss
```

It should display as list of bundles installed. Look
for **bindaas-api-key-tool . **It's status should be ACTIVE.

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="https://user-images.githubusercontent.com/225631/44552646-ea6e5680-a6f8-11e8-969d-e9f07ebc3725.png" width="1000" /></span>

If not ACTIVE start the bundle by executing following command

``` theme:
osgi> start <<bundle-id>>
```

bundle-id is displayed in the ss command.

Usage
-----

``` theme:
osgi>api-key-tool:setExpire <<api-key>> <<expiration>>
```

expiration date format must be mm/dd/yyyy
