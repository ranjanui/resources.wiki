## What is MongoDB
* Document Oriented NoSQL database, Non Relational database
* Schema-free, Based on Binary JSON(BSON)
* Organized in Group of Documents -> Collection
* Auto-sharding in order to scale horizontaly
* Simply query language. Rich, document based queries.
* Open Source(GNU AGPL v3.0)

## Difference between MongoDB vs RDBMS
* Collection vs Table
* Document vs row
* Field vs column
* Collection isn't strict about what goes in it(it's schema-less)

## Installtion
* Install binary files
* Create a folder for db:
  c:\data\db //for storing db

## Start MongoDB
* Run mongod - mongo deamon
* run mongo - start mongo

## Setting Environment Variable
put the path of bin folder of mongodb installation to path variable so that not need to go inside mongodb installation folder

## GUI Tools
Robomongo, Mongochef

## Command Tutorials
The Structure of data inside mongodb-
**Database -> Collections -> Documents**

### Create Database
* **use mydb** //if mydb is not exist it will create new one
* **db** //current selected db
* **show dbs** //list out all the database
* if there is no any document inside any db it will not going to list out

### Delete a database
* **use mydb** //choose which db you want to delete
* **db.dropDatabase()** //drop current selected db
* **show dbs**
 
### Create Collection
* **use mydb**
* **db.createCollection("name", option)** //create collection
   eg: db.createCollection("myCollection");

* **db.mycollection.insert({"name": "Jhon"})** //if collection is there created

### drop collection 
* db.mycollection.drop() //drop the collection

### Insert Documents
* **use school**
* **db.students.insert(
    {
       "studentNo" : "1",
       "first_name" : "Suresh",
       "last_name" : "kumar",
       "age" : 15
    }
   )**
* you can also insert multiple document using [] array
  **db.students.insert(
    [{
       "studentNo" : "1",
       "first_name" : "Suresh",
       "last_name" : "kumar",
       "age" : 14
    },
    {
       "studentNo" : "2",
       "first_name" : "Ramesh",
       "last_name" : "kumar",
       "age" : 15
    },
    {
       "studentNo" : "3",
       "first_name" : "Mangesh",
       "last_name" : "kumar",
       "age" : 16
    }
    ]
   )**

### Query Document
* **use school**
* **db.students.find()**
* **db.students.find().pretty()**
* **db.students.findOne()** //first document returned
* **db.students.find({"studentNo" : "2"})**
* **db.students.find({"age": {$gt : "16"}})** //student list whose age is greater than 16
* **db.students.find({"age": {$gte : "16"}})** //student list whose age is greater than equal to 16
* **db.students.find({"age": {$lt : "15"}})** //student list whose age is less than 15
* **db.students.find({"age": {$lte : "15"}})** //student list whose age is less than equal to 15
* **db.students.find({"age": {$ne : "15"}})** //student list whose age is not equal to 15

### And / Or condition
* **db.students.find({"first_name": "Suresh", "age": "10"})** // , (comma) for and
* **db.students.find({ $or : [{"first_name": "suresh"}, {"age": "15"}]})** // , (comma) inside $or
* **db.students.find({ "first_name": "Suresh", $or : [{"age": "15"}, {"age": "16"}]})** // first name is suresh and age is 15 or 16

### Update document
* **use school**
* **db.students.find().pretty()**
* **db.students.update({"_id": ObjectId('xyz')},{$set: {"last_name": "Some other sirname"}})** //update sir name whose id is given
* **db.students.find()**
* **db.students.update({"age": "16"},{$set: {"last_name": "Some other sirname"}})** //other conditions and update first document which meet condition
* **db.students.update({"age": "16"},{$set: {"last_name": "Some other sirname"}}, {multi: true})** //update multiple document which meets the condition

* db.students.save() //takes the entire json
  **db.students.save(
    {
       "id": ObjectId("xyz"),
       "studentNo": "9",
       "first_name": "Ranjan",
       "last_name" : "kumar",
       "age": "18"
    }
  )** 
 
