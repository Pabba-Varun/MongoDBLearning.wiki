Welcome to the MongoDBLearning wiki!


Commands for Basic mongo setup 
- show dbs : will give list of databases created 
- use {dbname} : will create or use existing db if name exists 
- db.{collectionName}.{query} - if collection name exists uses it or else create a new one 

- Query 
-------db.collection.find() - will give documents in collections
-------db.collection.find(filter,options) - will give documents in collections
-------db.collection.findOne(filter, options) - will give first document with matching condition in collections
-------db.collection.find().pretty() - will display documents in formatted way 
-------db.collection.insertOne({json_Object_data},options) - will add one document to the collection 
-------db.collection.insertMany([{json_Object_data}, {json_Object_data} ],options) - will add more than one document to the collection 
-------db.collection.updateOne({json_Object_data}, {$set: data}, options) - will update one document to the collection 
-------db.collection.updateMany({json_Object_data}, {$set:data}, options) - will update more than one document to the collection 
-------db.collection.replaceOne({json_Object_data}, data, options) - will replace one document from the collection 
-------db.collection.deleteOne({json_Object_data}, data, options) - will delete one document from the collection 
-------db.collection.deleteMany({json_Object_data}, options) - will delete more than one document to the collection 

Keywords
$set - used for update operation
$gt - greater than


Tips
- MongoDb actually uses BSON not JSON. 
- BSON stands for binary json for storing data in your database.
- update vs updateMany : in update we can directly pass the second object without $set 
