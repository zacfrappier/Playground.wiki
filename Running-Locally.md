### Frontend
Set the following in front-end/.env:
* REACT_APP_AUTH0_DOMAIN
* REACT_APP_AUTH0_CLIENT_ID
* PORT

To serve the frontend on the port specified in .env (default 3000):
```
cd front-end/
npm run start
```

### Backend
Set the following in back-end/.env:
* MONGO_URI
* PORT

To serve the frontend on the port specified in .env (default 3001):
```
cd back-end/
npm run start
```