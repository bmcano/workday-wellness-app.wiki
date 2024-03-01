## App

This project can be found at: https://bmcano.github.io/workday-wellness-app/

## Client Deployment

For hosting of the client, we utilized `GitHub Pages` as our source for deploying our React app.

In order to accomplish this, we utilized a library called `gh-pages`.
The link for the instructions and documentation can be found [here](https://github.com/gitname/react-gh-pages).

The steps for deployment are as follows:
- In the `production` branch, pull the update changes from main: `git pull origin main`
- Verify everything is working as intended on `localhost`
- Run `npm run deploy`, which will then compile the app and upload the changes to the `gh-pages` branch, this is deployment is connected to
- Merge changes in `production` back into `main`

### Issues and Solutions

- Home page not loading on GitHub Pages: https://stackoverflow.com/questions/58228017/react-router-v4-cant-load-page-on-github-pages/58280415#58280415
- Not able to find any other page other than Home page: https://github.com/rafgraph/spa-github-pages?tab=readme-ov-file

## Database Deployment

- Using `Mongo Atlas`
- [Mongo Atlas Login](https://account.mongodb.com/account/login?n=https%3A%2F%2Fcloud.mongodb.com%2Fv2%2F65dfbe05f30cce550a697a97&nextHash=%23clusters&signedOut=true)

### Database Notes

- We could prepopulate the database with stub data as we do with localhost, just for the sake of demoing


## Server 

- Using `Render`
- [Render Login](https://dashboard.render.com/)

The steps for deployment are as follows:
- In the `production` branch, pull the update changes from main: `git pull origin main`
- Verify everything is working as intended on `localhost`
- On the Render project dashboard, redeploy on the latest commit to the `production` branch
- Merge changes in `production` back into `main`

### Issues and Solutions

#### Session Memory Leak:
During initial deployment the server runs mostly as intended, but the `req.session._id` implementation for session management does not work because the logs state that using Express session causes memory leaks in production.

The current potential solution is utilizing the `JsonWebToken` library and reworking the entire server implementation. **WIP**


