Bindaas Mongo data source provider naturally supports all the [query and projection operators](https://docs.mongodb.com/manual/reference/operator/query/).

# Comparison Query Operators
Bindaas also supports comparison query operators such as [$gt](https://docs.mongodb.com/manual/reference/operator/query/gt/) as shown above.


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

# Regular Expressions ($regex)

Bindaas supports regular expressions, as shown below.
> {
	"_operation" : "find" ,
	"_operation_args" : {
							"query" : {'item': {$regex: "mp", $options: "i"}},
							"fields" :{ 'type' : 0 },
							"skip" : 0,
							"limit" : 1000,
							"sort" : {'qty': -1, '_id':1}
						}
}
                   

For more information on using regular expressions in your mongo query, please refer to the [documentation](https://docs.mongodb.com/manual/reference/operator/query/regex/#op._S_regex).


# Projection Operators
Bindaas supports projection operators such as [$meta](https://docs.mongodb.com/manual/reference/operator/projection/meta/#proj._S_meta) as shown below:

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
                