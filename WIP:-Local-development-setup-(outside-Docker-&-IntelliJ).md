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

2. You should be able to start the backend locally from the `backend` directory by running:
```
./gradlew bootRun --args='--spring.profiles.active=okta-local,local'
```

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
<img width="1167" alt="Screen Shot 2022-05-06 at 3 52 59 PM" src="https://user-images.githubusercontent.com/20211771/167461496-d1a8b256-a11c-4db3-bf87-9e30cdad1ce9.png">

- To the left of the green hammer, you should click the dropdown and select "Edit Configurations..."
<img width="1432" alt="Screen Shot 2022-05-09 at 12 06 54 PM" src="https://user-images.githubusercontent.com/20211771/167461319-899bb305-aa32-4d81-bfd5-b6cac470d465.png">

- That should open a new window called "Run/Debug Configurations", open the "npm" tab and click "Frontend".

- Set "Environment:" to `BROWSER=none` and click "Apply". Ignore the other options.
<img width="1035" alt="Screen Shot 2022-05-06 at 3 57 50 PM" src="https://user-images.githubusercontent.com/20211771/167461901-d0f841b5-7ee0-4187-8e70-64f6ea469050.png">

- Open the "Spring Boot" tab and click "Backend".

- Set the following:
  - "Active profiles:" to `okta-local,local`
  - "Environment variables:" to the values in the repository's `.env` file as a comma separated list and without the double quotes (e.g. `SMARTY_AUTH_ID=123,SMARTY_AUTH_TOKEN=123,OKTA_API_KEY=123`)

- You should now be able to run both the frontend and backend from IntelliJ by selecting them and pressing the "green play triangle" (or on Mac `^R`)
<img width="423" alt="Screen Shot 2022-05-09 at 12 17 06 PM" src="https://user-images.githubusercontent.com/20211771/167463431-6d72f1be-71f4-492d-a0a7-b18f49a69204.png">

<img width="360" alt="Screen Shot 2022-05-09 at 12 17 17 PM" src="https://user-images.githubusercontent.com/20211771/167463454-2b0fbb27-654f-4f33-97a0-247703e962b6.png">

