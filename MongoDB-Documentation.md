Getting started 

Below you will find useful resources for understanding the basics of MongoDB. Please reference these while you are becoming acclimated to the fundamentals of using this database. 


Here is a comprehensive video all about the set up and basics of mongoDB
https://www.youtube.com/watch?v=2QQGWYe7IDU

Here is a link to the mongoDB community support forum
https://www.mongodb.com/community/forums/


Register here for the MongoDB Cloud Atlas
https://www.mongodb.com/cloud/atlas/register?utm_campaign=traversy_media&utm_source=youtube&utm_medium=influencers&utm_term=atlas

Download the MongoDB Compass GUI
https://www.mongodb.com/products/compass


Here is a link for a cheat sheet of MongoDB commands 
https://gist.github.com/codeSTACKr/53fd03c7f75d40d07797b8e4e47d78ec

Installing MongoDB
Sign up for a free MongoDB Atlas account at https://www.mongodb.com/cloud/atlas/register. Once you have signed up, log in to your MongoDB Atlas account.

From the MongoDB Atlas dashboard, click the "Build a New Cluster" button.

In the "Choose a Cluster Tier" section, select the "M0" tier. This is the free tier of MongoDB Atlas.

Choose the region where you want to deploy your cluster, and click the "Create Cluster" button.

Once your cluster is created, click the "Connect" button for the cluster.

In the "Connect to Cluster" dialog box, click the "Connect your application" button.

Select "MongoDB Shell" as the driver and "Version 4.4 or later" as the version. Then, copy the connection string and paste it into a text editor.

Replace the "<password>" placeholder in the connection string with your MongoDB Atlas password.

Open a terminal window and run the following command to install the MongoDB Shell


brew install mongodb/brew/mongodb-community-shell

Setting up MongoDB

Open a terminal window and run the following command to start the MongoDB Shell:

mongosh "YOUR_CONNECTION_STRING" --username YOUR_USER_NAME

Here is an example: To get your database up an running in the mongodb shell input this command into your terminal 
mongosh "mongodb+srv://username:password@clustername.mongodb.net/database-name?option=value" --username YOUR_USER_NAME

Fill in all the highlighted fields with your credentials from the connection string.  

Replace "<connection_string>" with the connection string that you copied from the MongoDB Atlas dashboard.


MongoDB is now set up and ready to use!






Using MongoDB In the Terminal 
Here are some basic commands that you can use to interact with MongoDB:


To create a new database, use the following command:


use <database_name>

Replace "<database_name>" with the name of the database that you want to create.



To create a new collection inside a database, use the following command:

db.createCollection("<collection_name>")
Replace "<collection_name>" with the name of the collection that you want to create.



To insert a new document into a collection, use the following command:

db.<collection_name>.insertOne(<document>)


Replace "<collection_name>" with the name of the collection that you want to insert the document into, and "<document>" with a valid JSON document.



To query documents in a collection, use the following command:

db.<collection_name>.find(<query>)


Replace "<collection_name>" with the name of the collection that you want to query, and "<query>" with a valid MongoDB query.


For more information, refer to the official MongoDB documentation: https://docs.mongodb.com/manual/

Want more commands? Check here!
https://gist.github.com/codeSTACKr/53fd03c7f75d40d07797b8e4e47d78ec
Using the MongoDB Compass GUI

Connecting to a MongoDB Instance
Open MongoDB Compass on your local machine.
Click the "New Connection" button.
Select "Connect using MongoDB URI" and enter the MongoDB URI for your instance.
Click "Connect".
Viewing Data
To view a database, click on the database name in the left-hand panel.
To view a collection within the database, click on the collection name.
To view an individual document, click on the document in the right-hand panel.
Querying Data
Click on the "Filter" button to bring up the query builder.
Select the fields and conditions that you want to query.
Click "Apply" to execute the query.
Modifying Data
To modify a document, select the document and click the "Edit" button.
Make your changes in the document editor and click "Save".
Adding Data
To add a document to a collection, click the "Add Document" button.
Enter the document data in the document editor and click "Save".
Deleting Data
To delete a document, select the document and click the "Delete" button.
Confirm the deletion in the confirmation dialog box.
These are just a few basic steps to get you started with MongoDB Compass GUI. For more information, refer to the official MongoDB Compass documentation:[ https://docs.mongodb.com/compass/current/](https://docs.mongodb.com/compass/current/)

Creating a Cluster 
and Using The Cloud Atlas 


Sign up for a free MongoDB Atlas account at https://www.mongodb.com/cloud/atlas/register. Once you have signed up, log in to your MongoDB Atlas account.

From the MongoDB Atlas dashboard, click the "Build a New Cluster" button.

In the "Choose a Cluster Tier" section, select the "M0" tier. This is the free tier of MongoDB Atlas.

Choose the region where you want to deploy your cluster, and click the "Create Cluster" button.

Once your cluster is created, you can view its status from the MongoDB Atlas dashboard.



Connecting to a Cluster
To connect to your cluster, click the "Connect" button for the cluster.

In the "Connect to Cluster" dialog box, click the "Connect your application" button.

Select the appropriate driver and version for your application.

Copy the connection string and paste it into your application's code.

Creating a Database and Collection
To create a new database, click the "Collections" button for your cluster.

Click the "Add My Own Data" button.

Enter a name for your database and click the "Create Database" button.

To create a new collection, click the "Add Collection" button.

Enter a name for your collection and click the "Create" button.

Inserting Data
To insert data into a collection, click the "Insert Data" button for the collection.

Enter a JSON document for the data that you want to insert.

Click the "Insert" button.

Querying Data
To query data in a collection, click the "Query" button for the collection.

Enter a query in the query editor.

Click the "Run Query" button.

These are just a few basic steps to get you started with MongoDB Atlas. For more information, refer to the official MongoDB Atlas documentation: https://docs.atlas.mongodb.com/