This document contains instructions to run frontend, android and backend projects. As well as importing the data dump into your machine. First things, first:

## Backend
To run the backend
- clone the repository with `git clone git@github.com:bounswe/bounswe2018group2.git`
- cd into backend/workhub `cd backend/workhub`
- run `npm install` to install dependencies
- copy `.env.example` into `.env.local` and fill it with necessary values
```
MYSQL_HOST is the host name of the mysql server you are using example: `localhost`
MYSQL_USERNAME is the username of the mysql server you are using
MYSQL_PASSWORD is the password of the username of the mysql server you are using
MYSQL_DATABASE is the your database name
AWS_KEY_ID is AWS key id
AWS_SECRET_KEY is AWS secret key
```
After you successfully added `.env.local`:
- run `npm run migrate` to migrate the db
After a successful migration, you can start the app with `npm run start`.

To test whether the app is started correctly, you can visit `http://localhost:3000`.

## Frontend
To run the frontend; firstly you need to start backend server else you don't see much.
- clone the repository with `git clone git@github.com:bounswe/bounswe2018group2.git`
- cd into frontend `cd frontend`
- run `yarn` to install dependencies
- run `yarn start` to start development server.

## Android
Running android requires android studio.
- clone the repository with `git clone git@github.com:bounswe/bounswe2018group2.git`
- import android folder into an Android Studio workspace.
- press run.