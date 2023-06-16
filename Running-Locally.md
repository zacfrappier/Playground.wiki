### Frontend
Set the following in front-end/.env:
| Variable | Description |
| ----------- | ------------ |
| REACT_APP_AUTH0_DOMAIN     | Auth0 Application Domain |
| REACT_APP_AUTH0_CLIENT_ID  | Auth0 Application Client ID |
| REACT_APP_AUTH0_AUDIENCE   | Auth0 API Audience identifier |
| PORT                       | Port to serve the frontend from |

To serve the frontend on the port specified in .env (default 3000):
```
cd front-end/
npm run start
```

### Backend
Set the following in back-end/.env:
| Variable | Description |
| ----------- | ------------ |
| MONGO_URI   | URI for the Mongo DB |
| PORT        | Port to server the backend from 1|

To serve the frontend on the port specified in .env (default 3001):
```
cd back-end/
npm run start
```