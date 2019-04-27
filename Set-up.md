# Adonis
## Prerequisites

* Install Node.js [here](https://nodejs.org/en/download/)

* Install Yarn [here](https://yarnpkg.com/lang/en/docs/install/#windows-stable)

* Install Adonis with `yarn add global @adonisjs/cli`
### CMD

Within the directory /Jasper write the following to install all dependencies:
* `yarn install`

## Running The Application
To start the application run
* `yarn start` or `adonis serve --dev`

To run test if your code meets coding coventions
* run `yarn lint`

***
# SQLite

1. Download [the database file](https://github.com/TunaButter/jasper_db/blob/master/jasper_dev.db?raw=true) and place it under the `<App root directory>/database` folder.

2. Make sure your `.env` has the following lines:
```
DB_CONNECTION=sqlite
DB_DATABASE=jasper_dev
```

## Migration
* Run `adonis migration:run` to generate the tables. 
* Run `adonis migration:rollback` to purge the tables.
* Run `adonis migration:refresh` to perform a rollback and then runfrom start
* Run `adonis seed` to populate databases tables

## Sqlite shell (Optional)
### Windows(64-bit)
1. Download [the binaries](https://sqlite.org/2018/sqlite-dll-win64-x64-3260000.zip) and [the command line tool](https://sqlite.org/2018/sqlite-tools-win32-x86-3260000.zip) and place them under `C:\Windows\System32`
2. Open a command line tool from the `<App root directory>/database` and run `sqlite3 jasper_dev.db`

## References

* [SQLite 3 Commands](https://www.sitepoint.com/getting-started-sqlite3-basic-commands/)

# Outlook 
1. Download [this script](https://github.com/TunaButter/jasper_db/blob/master/room.sql?raw=true) and put it in `database/`. To execute the script, within the sqlite3 shell, run `.read room.sql`. This will populate the database with some mock rooms whose schedules are hosted on the Outlook account.

2. Add these lines to the `.env` file:
```
  MICROSOFT_APP_ID=292802e3-a198-4e18-ab66-8ea5e7968922
  MICROSOFT_APP_PASSWORD=beguX64??cjmDDRVIJ676+!
  MICROSOFT_REDIRECT_URI=http://localhost:3333/authorize
  MICROSOFT_SCOPES=user.read calendars.readwrite openid profile offline_access 
  MICROSOFT_HOST=https://login.microsoftonline.com
  MICROSOFT_AUTHORIZE_ENDPOINT=common/oauth2/v2.0/authorize
  MICROSOFT_TOKEN_ENDPOINT=common/oauth2/v2.0/token
```

3. To get access token from the Outlook account, go to `http://localhost:3333/authenticate` where you will be prompted to login. Use the following credentials (**You will only have to do this once. The application will refresh the access token every half hour as long as it is running**):
    * Username: cdhj_rooms@outlook.com
    * Password: TheJarvis

4. You may [log into Outlook](https://login.live.com/login.srf?wa=wsignin1.0&rpsnv=13&ct=1550409622&rver=7.0.6737.0&wp=MBI_SSL&wreply=https%3a%2f%2foutlook.live.com%2fowa%2f%3fRpsCsrfState%3d081f66df-1481-3899-cbfb-36f08078a725&id=292841&aadredir=1&whr=gmail.com&CBCXT=out&lw=1&fl=dob%2cflname%2cwld&cobrandid=90015) using the above credentials view the schedules(calendars) of mock rooms.  