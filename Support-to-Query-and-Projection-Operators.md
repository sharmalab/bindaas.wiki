Bindaas Mongo data source provider naturally supports all the [query and projection operators](https://docs.mongodb.com/manual/reference/operator/query/).

# Comparison Query Operators
Bindaas also supports comparison query operators such as [$gt](https://docs.mongodb.com/manual/reference/operator/query/gt/).

> {
	"_operation" : "find" ,
	"_operation_args" : {
							"query" : {'qty': {$gt: 50}} ,
							"fields" :{ 'type' : 0 },
							"skip" : 0,
							"limit" : 1000,
							"sort" : {'qty': -1, '_id':1}
						}
}


# Element Query Operators
Bindaas supports the [element](https://docs.mongodb.com/manual/reference/operator/query-element/) query operators, $exists and $type.

> {
"_operation" : "find" ,
"_operation_args" : {
"query" : {'qty': { $exists: true }} ,
"fields" :{},
"skip" : 0,
"limit" : 1000
}
}


The above query returns the documents where the property 'qty' exists.

> {
"_operation" : "find" ,
"_operation_args" : {
"query" : {'qty': { $type: double }} ,
"fields" :{},
"skip" : 0,
"limit" : 1000
}
}      

The above query returns the documents where the property 'qty' consists of a value type of double.  

# Regular Expressions

Bindaas supports regular expressions [($regex)](https://docs.mongodb.com/manual/reference/operator/query/regex/#op._S_regex).
> {
	"_operation" : "find" ,
	"_operation_args" : {
							"query" : { 'item' : {$regex: "$item$", $options: "i"}, 'type' : {$regex: "$type$", $options: ""}} ,
							"fields" :{ '_id' : 0 },
							"skip" : 1,
							"limit" : 1000,
							"sort" : {'qty': -1, '_id':1}
						}
}
             

    



# Projection Operators
Bindaas supports projection operators such as [$meta](https://docs.mongodb.com/manual/reference/operator/projection/meta/#proj._S_meta).

> {
	"_operation" : "find" ,
	"_operation_args" : {
							"query" : {},
							"fields" :{'item': {$meta:'textScore'}},
							"skip" : 0,
							"limit" : 1000,
							"sort" : {'qty': -1, '_id':1}
						}
}
                