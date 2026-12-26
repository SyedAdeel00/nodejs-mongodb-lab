# Basics
 - Distributed Database - A database where data is stored across multiple computers instead of just one.
  - Why? To handle large amounts of data and many users.
  - How? Multiple servers share the work, making the database faster, more scalable, and more reliable.
  - Eg: Amazon uses multiple servers so millions of users can shop at the same time.

 - MongoDb stores data in JSON like object ( JavaScript Object Notation )
  - json = 
 -{
    "_id": 2,
    "name": {
        "first_name": "XYZ",
        "last_name":"MNO",
    },
    "title": "The first Program",
  }
 
 - Polymorphic Data: when one collection stores similar data related to different type of entities.
  - example: one comment collecion storing comments on photo, products, videos, etc.
 
 - Flexible Schema - When documents in the same collection can have different fields or structures.
  - Eg: One user document has name, email, while another has name, email, age.

 