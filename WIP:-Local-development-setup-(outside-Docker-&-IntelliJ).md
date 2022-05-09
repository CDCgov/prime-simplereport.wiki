## Setup
1. Have the following installed
- postgreSQL ([Homebrew](https://formulae.brew.sh/formula/postgresql))
- ngnix ([Homebrew](https://formulae.brew.sh/formula/nginx))
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=mac)
2. Have followed most of the steps on README (TODO: specify up to where)

## Local development setup
### Database
1. In the project root, run the following to create the local database and metabase, run:
```
POSTGRES_USER=$USER LIB_DIR="$(pwd)/backend/db-setup" POSTGRES_DB=postgres ./backend/db-setup/create-db.sh
POSTGRES_USER=$USER LIB_DIR="$(pwd)/backend/db-setup" POSTGRES_DB=postgres ./backend/db-setup/create-metabase-db.sh
```

### nginx
1. Copy the repo's `nginx/default.conf` file into your local nginx servers directory. This may look something like:
```
cp nginx/default.conf /usr/local/etc/nginx/servers/default.conf
```

2. In the newly copied `/usr/local/etc/nginx/servers/default.conf` update any mentions of
- `http://frontend:3000` to `http://localhost:3000`
- `http://backend:8080` to `http://localhost:8080`

3. Copy the `certs` directory to your local nginx directory. This may look something like:
```
cp -r certs /usr/local/etc/nginx
```

4. Open your local `nginx.conf` file in the editor of your choice.
```
vi /usr/local/etc/nginx/nginx.conf
```

5. In your local `nginx.conf` file, comment out the entire `server` block that is listening on port `8080`. The server block may look something like:
```
server {
   listen        8080;
   server_name   localhost;
   ...
   ... 
}
```
6. You should now be able to start nginx. Run `sudo nginx`. If you need to stop it, run `sudo nginx -s stop`.

### Backend
1. Create a `application-local.yml` file in the repo's `backend/src/main/resources` directory
```
touch backend/src/main/resources/application-local.yml
```
TODO: figure out if OK to include application-local.yml


./gradlew bootRun --args='--spring.profiles.active=okta-local,local'


### Frontend
1. Create a '.env.local` file in the repo's `frontend/src` directory
```
touch frontend/src/.env.local
```

2. Copy and save the content below into that newly created file:
```
REACT_APP_BASE_URL=https://localhost.simplereport.gov
REACT_APP_BACKEND_URL=https://localhost.simplereport.gov/api
PUBLIC_URL=/app/
REACT_APP_OKTA_ENABLED="true"
REACT_APP_DISABLE_MAINTENANCE_BANNER="true"
```

### Common Errors
- When starting the backend, if you get an error saying something like the role "simple_report_no_phi" already exists or is already created, you may need to run the following:
  1. `psql`
  2. `DROP role "simple_report_no_phi"`

## IntelliJ IDEA setup
### Caveat
- Make sure you didn't already open the repo in IntelliJ
- If you mess up somewhere do  `sudo rm -rf .idea` in the project root to start from scratch

After opening the project,
- You should see the following alerts, appear in the lower right hand corner.
<img width="521" alt="Screen Shot 2022-05-06 at 3 38 48 PM" src="https://user-images.githubusercontent.com/20211771/167213935-13efb00f-5964-4b5d-927a-79621e39ef88.png">

- TODO: Click "Load" or "backend"?

- Open the `backend/src/main/java/gov/cdc/usds/simplerepot/SimpleReportApplication.java` file in IntelliJ
- You should see a banner near the top of the editor, saying "Module JDK is not defined", click "Setup SDK".
<img width="1411" alt="Screen Shot 2022-05-06 at 3 40 39 PM" src="https://user-images.githubusercontent.com/20211771/167453416-b743f88d-a346-4cc9-87d2-218d99992439.png">

- That should open a dropdown, you should click the appropriate "Oracle OpenJDK version"
<img width="717" alt="Screen Shot 2022-05-06 at 3 47 03 PM" src="https://user-images.githubusercontent.com/20211771/167454128-a858cde9-006d-4905-ab00-bf5d5c41664f.png">

- Once that is done, you should start seeing green arrows to the right of the line numbers in that file
<img width="1398" alt="Screen Shot 2022-05-09 at 11 25 10 AM" src="https://user-images.githubusercontent.com/20211771/167455588-bc56ac91-f9df-4f9d-8072-636b54ff4292.png">

