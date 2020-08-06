# If you want to run this application on your server

1. Install NodeJS v12.18.3 or above.
2. Install MongoDB, and create a database for this app
3. Have some authentication method(e.g. Shibboleth) set up and make "/p" sub path of the application login required. For example, if SlideChat will be running on "/slidechat", then "/slidechat/p" should be protected by login.
4. Download a built version from release, or clone the repo and build from source(see instruction for developers).
5. Put the database username, database password and session secret (a random string to encrypt session) into `secrets.js` in the root directory of the app.
   Example:

```js
module.exports = {
	dbUser: "slidechat",
	dbPsw: "password",
	sessSecret: "secret",
};
```

6. Modify `config.js` in the root directory of this app if needed(e.g. change database URL, file storage path, etc). For hosting on paths other than "/slidechat", it is also required to modify the client source and instructor client source and rebuild, clone the repo is needed.
7. Put IDs of instructors into `instructorList.json` in the root directory of the app.
8. Navigate to the root directory of the app and run `npm i` to install all dependencies.
9. Run `npm run deploy` to deploy the app.

## For maintaining the app

The app is deployed with [pm2](https://www.npmjs.com/package/pm2) and will restart automatically when crashed.

To **restart** the app manually:
Navigate to the root directory of the app, run

```sh
npx pm2 restart SlideChat
```

If there is no other apps deployed with `pm2`, you can also use `npx pm2 restart 0`

To **start the app automatically on startup**:
Check out instructions on [pm2 documentations](https://pm2.keymetrics.io/docs/usage/startup/)

To **stop** the app:

```sh
npx pm2 delete SlideChat
```

To **add instructors**:
Just add their ID to `instructorList.json`, it will be loaded automatically when they first log into the instructor page.

To **remove an instructor**:
Remove their ID from `instructorList.json` and restart the server
