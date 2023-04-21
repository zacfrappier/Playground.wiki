adding auth0

source :
https://manage.auth0.com/dashboard/us/dev-ezr2jpqdbryydw6b/applications/eMOOQBCyMCJetoVIKMYGdimT3mGs0Uvd/quickstart

in terminal :
npm install @auth0/auth0-react
npm i @auth0/auth0-react

set up video:
https://www.youtube.com/watch?v=pAzqscDx580


The following only used for development, will be changed on production:
create .env file , child of src folder, write two lines, domain and ID
import .env to gitignore files


modify index.js files

when signing in, add your local host to the callback url 
https://manage.auth0.com/dashboard/us/dev-ezr2jpqdbryydw6b/applications/eMOOQBCyMCJetoVIKMYGdimT3mGs0Uvd/settings