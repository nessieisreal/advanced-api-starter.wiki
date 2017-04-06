We will be using MongoLab for cloud data storage.  If you want to store your data locally as you develop, you will need to install MongoDB on your machine.  To simplify this course, we are using MongoLab.  

1. Navigate to https://mlab.com/ and sign up.  (Must verify your email after signing up to continue.)

2. Once you have verified your email address, the `Create New` button under **MongoDB Deployments** will become enabled.  Click that button.  

3. Select `Single Node` and the `Sandbox` free option.  Set the `Database Name` to `caponeapis` and leave the other options as default.

4. Click `Create new MongoDB Deployment`.  

5. Click on your newly created deployment to see details.  The connection string will be displayed at the top.  You will see you need a user and password to connect using this string.  

6. Click on the `Users` tab and then `Add Database User`.  

7. Set up a user and password for your database user.  

8. Copy the connection string from the top of the page and paste into the app in `app.js` where it says `mongo_db_connection_string`.  Uncomment this code block and replace the username and password in the connection string with the username and password you just created in the previous step.  You are now ready to run the app and connect to the cloud data storage.