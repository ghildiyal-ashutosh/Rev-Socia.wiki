Installation Procedure:

Server-Side-Repo: https://github.com/ghildiyal-ashutosh/Rev-Socia-Node-Server

Once you have this repo on your system you need to make the following changes:

Server-Side:

1. comment out the mongoose.connect statement in server.js file. 

2. Write this new statement :  mongoose.connect('mongodb://127.0.0.1/name of your local database');

3. Comment out  app.listen(process.env.PORT || 3000);

4. Write this statement app.listen(3000)

5. Your server side is all set

Client-Side:

1. Remover server.js file from Rev-Socia Folder.

2. Make one small change in package-json file : replace ng server.js with ng serve 

3. Open services folder in src . Ever js file in this directory has a link to heroku node server at the top and a comment mentoning the link to local host.

4. Remove heroku node server linke from each one of them and make comment (local host link) a statemnet.

5. You are all set to use Rev-Socia on your local machine.
