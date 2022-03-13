As previously mentioned in the Docker section, we must analyse and store the models in order to offer them through the API, in order to check the stored in the db, we need some basic stuff from Mongo.

The quickest way to access and check the collections in the database is with Mongosh, the MongoDB Shell. Follow the steps in [docs.mongodb.com/mongodb-shell/](https://docs.mongodb.com/mongodb-shell/) to install it, for a more visual version we have [MongoDB Compass](https://www.mongodb.com/try/download/compass).

By the moment, we are running everything in localhost and no security to access the database is configured, so if the service is running the connection is default set in Mongosh and Compass, to access from Mongosh and check an example model:

```
mongosh
use mar # in order to connect to mar database
db.models.findOne() # we list one of the many models stored

# To list a higher number of models:
db.models.findMany()
```

For more documentation about Mongo and its tools, refer to [MongoDB Documentation](https://docs.mongodb.com/).