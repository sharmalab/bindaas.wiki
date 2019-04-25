Bindaas supports Update. It is displayed under the Update/Delete API:
![](https://user-images.githubusercontent.com/225631/42891171-af4527f2-8a7c-11e8-98ac-d110d430d1b9.png)

Make sure to use the $set flag in the update.
![](https://user-images.githubusercontent.com/225631/42891169-af2eaa04-8a7c-11e8-99c9-20a702de47a9.png)

A sample query:
> {
	"_operation" : "update" ,
	"_operation_args" : {
							"query" : { 'name' : 'Aman' } ,
							"update": {$set: { 'age' : 79, 'phone': '404 111 7777'}},
							"upsert": 'true',
							"multi" : 'true'
						}
}
  

A sample output:
> Server Response
{ 'rowsAffected' : 2 ,  'operation' : 'update' , 'query' : {"name":"Aman"} , 'upsert': true , 'multi': true }


The progress on this development has been listed under https://github.com/sharmalab/bindaas/issues/19.

In order to update or query a mongo document based on a dictionary (json), simply don't use the quotes around the variable, e.g. `"update": {$set: { 'fields' : $fields$ }},` instead of something like `"update": {$set: { 'fields' : parse('$fields$') }},`