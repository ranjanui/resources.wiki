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




