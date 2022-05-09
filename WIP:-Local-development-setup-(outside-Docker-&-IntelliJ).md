## Setup
Have the following installed
- postgreSQL ([Homebrew](https://formulae.brew.sh/formula/postgresql))
- ngnix ([Homebrew](https://formulae.brew.sh/formula/nginx))
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=mac)

## Local development setup
### Database
In the project root, run the following to create the local database
```
POSTGRES_USER=$USER LIB_DIR="$(pwd)/backend/db-setup" POSTGRES_DB=postgres ./backend/db-setup/create-db.sh
```

in backend need application.local.yml put here backend/src/main/resources/application-local.yml
see nick's DM


### nginx
Copy the repo's `nginx/default.conf` file into your local nginx servers directory.
It may look something like:
```
cp nginx/default.conf /usr/local/etc/nginx/servers/default.conf
```
In the newly copied `/usr/local/etc/nginx/servers/default.conf` update any mentions of
- `http://frontend:3000` to `http://localhost:3000`
- `http://backend:8080` to `http://localhost:8080`

copy certs folder to /usr/loca/etc/nginx

./gradlew bootRun --args='--spring.profiles.active=okta-local,local'

## IntelliJ IDEA setup
**Note**: If you mess up somewhere do  `sudo rm -rf .idea` in the project root to start from scratch





<img width="521" alt="Screen Shot 2022-05-06 at 3 38 48 PM" src="https://user-images.githubusercontent.com/20211771/167213935-13efb00f-5964-4b5d-927a-79621e39ef88.png">

