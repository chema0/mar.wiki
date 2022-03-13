With the services running, we can access to the playground of GraphQL to test the queries and check the documentation. In our browser we just have to navigate to [localhost:8080/playground](http://localhost:8080/playground).

This is an example of custom query that recovers the first 20 Ecore models:

```
query Models($first: Int, $type: ModelType) {
  models(first: $first, type: $type) {
    id
    type
    stats {
      packages
      classes
    }
  }
}
```  

Query variables:

```
{
  "first": 20,
  "type": "ECORE"
}
```

More information about GraphQL play ground can be found here [github.com/graphql/graphql-playground](https://github.com/graphql/graphql-playground).


