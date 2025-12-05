# What is databases?
<br>
A database is an organized collection of data that can be stored, managed, and retrieved efficiently.
<br>
There are some important point about Database:
<br>
Stores information —> such as customer details, product inventory, bank transactions, etc.
<br>
Organized —>Data is arranged in a structured way (means data are arranged in table in rows and columns form) so it’s easy to search and update.
<br>
Managed by software —> A Database Management System (DBMS) like MySQL, Oracle, or MongoDB controls access and operations.
<br>
Efficient retrieval — >You can quickly search, filter, and analyze large amounts of data.
Secure — Databases can protect data with passwords, permissions, and encryption.

# What is MongoDB?
MongoDB is an NoSQL database ,document oriented database that is used to store large amounts of data in a flexible and scalable way. It Stores data in the form of JSON like document (key-value pair) instead of table.It is flexible,fast and easy to scale for modern web applications.
<br>
<b>Features of MongoDB :</b>
<br>
1. Document oriented:
<br>
Data is stored in documents like:

```bash
{
  "name": "Nitish",
  "course": "BCA",
  "skills": ["JavaScript", "C", "Java"]
}
```
<br>
2. Schema-less :
<br>
You don’t need to define a fixed structure (schema) for data.
<br>
3. High Scalability:
<br>
Easily handle large data by distributing it across servers (sharding).
<br>
4. Fast Performance :
<br>
Fast Read and Write operations.
<br>
5. Open source and free.

# Structure of MongoDB ?
MongoDB stores data in collection and documents.
<br> 
Collection: A collection is a group of  MongoDB documents.
<br>
Documents: A set of key-value pairs.

<br>
<b>MongoDB has the following hierarchy:</b>
<br>

```bash

MongoDB Server
   └── Database
         └── Collections (similar to tables like MySQL)
                 └── Documents (similar to rows like MySQL)
```
Example:

```bash
Database -> college

Collection -> students

Document ->
       {
         "name": "Rahul",
         "age": 21,
         "course": "BCA"
       }

```

# Brief History of MongoDB:

```bash

MongoDB was developed by a company named 10gen in 2007.

It was originally created as part of a Platform-as-a-Service (PaaS) project.

Developers at 10gen realized the need for a flexible, scalable, document-based database, which led to the creation of MongoDB.

MongoDB was officially released as an open-source NoSQL database in 2009.

The name “Mongo” comes from “humongous”, showing its ability to handle very large data.

In 2013, the company 10gen was renamed to MongoDB Inc., focusing entirely on the database.

In 2016, the cloud version MongoDB Atlas was launched, allowing users to run MongoDB on the cloud easily.

Today, MongoDB is one of the most widely used NoSQL databases, especially in modern web applications

```
 # SQL vs NoSQL 
 
 ```bash
 Feature	              SQL Databases	                         NoSQL Databases
1.Data Model           	 Relational (tables)                   Non-relational(documents,key-value,graph,column)
2.Schema	                 Fixed schema	                     Schema-less, flexible
3.Data Storage Format       Rows and columns                     JSON-like documents, key-value, graph, column
4.Query Language            Uses SQL                             No standard language (varies by database)
5.Best For               Complex queries, structured data        Big data, unstructured or semi-structured data
6.Performance	        Slower for large, unstructured data	      Faster for large-scale distributed systems
7.Examples	               MySQL, PostgreSQL	                    MongoDB, Cassandra

```

# JSON :
<br>
JSON (JavaScript Object Notation) is a lightweight data-interchange format used to store and transmit data between a server and a client.

```bash
// why we use json :

JSON is widely used for several reasons:

Lightweight & Readable : It has a simple structure with minimal syntax.

Language-Independent : Although derived from JavaScript, JSON is supported in almost all programming languages (e.g., Python, Java, PHP, C++).

Data Exchange Format : It is used to transfer data between web applications and servers, commonly in APIs.

Fast Parsing : Compared to XML, JSON parsing is faster and more efficient.

Structured & Scalable : JSON supports nested objects and arrays, making it suitable for complex data structures.




JSON (JavaScript Object Notation) supports six primary data types:

String : "Hello, World!"

Number : 123, 45.67

Boolean : true, false

Null : null

Array : [1, 2, 3, "hello"]

Object : {"name": "Nitish", "age": 21}

```
# BSON :
<br>
BSON (Binary JSON) is a binary-encoded serialization format used to store documents in MongoDB. It is similar to JSON but supports additional data types and is optimized for fast processing.

```bash
MongoDB uses BSON instead of JSON because:

Efficient Storage : BSON is a binary format, which makes it smaller and faster to encode and decode than plain JSON.

BSON is already in machine-readable format, so it's faster to encode and decode compared to parsing a JSON string.

Supports More Data Types : Unlike JSON, BSON supports:

Date (e.g., ISODate("2025-04-01T12:00:00Z"))

Binary Data (e.g., images, files)

Decimal128 (high-precision floating-point numbers)

ObjectId (unique identifiers)

Code (To store JavaScript code ):
const scopedCode = new Code("function(x) { return x + y; }", { y: 5 });


Fast Query Performance : BSON allows MongoDB to index and search documents quickly.

Document Embedding : BSON supports nested objects and arrays, making it ideal for NoSQL document databases.




MongoDB automatically converts JSON to BSON when storing data and converts BSON back to JSON when retrieving data.

```
<br>
<b>EXAMPLE</b>
<br>
In JSON You Write:

```bash 

{
    "Name" : "Nitish",
    "age" : 21
}

```
<br>
BSON (what MongoDB stores internally):

```bash

\x16\x00\x00\x00\x02name\x00\x07\x00\x00\x00Nitish\x00\x10age\x00\x15\x00\x00\x00\x00

```
# Document Embedding :
<br>
Document Embedding refers to the practice of storing related data within a single document rather than spreading it across multiple collections.
