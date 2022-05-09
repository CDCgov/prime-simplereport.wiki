## Setup
Have the following installed
- postgreSQL ([Homebrew](https://formulae.brew.sh/formula/postgresql))
- ngnix ([Homebrew](https://formulae.brew.sh/formula/nginx))
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=mac)

## Local development setup
### Database
 
Running DB locally
run this:
POSTGRES_USER=$USER LIB_DIR="$(pwd)/backend/db-setup" POSTGRES_DB=postgres ./backend/db-setup/create-db.sh

in backend need application.local.yml put here backend/src/main/resources/application-local.yaml
see nick's DM

Running ngnix
copy default.conf into directory /usr/local/etc/nginx/servers
change frontend and backend to localhost

copy certs folder to /usr/loca/etc/nginx

./gradlew bootRun --args='--spring.profiles.active=okta-local,local'

## IntelliJ setup
If you mess up somewhere do  `sudo rm -rf .idea`



<img width="521" alt="Screen Shot 2022-05-06 at 3 38 48 PM" src="https://user-images.githubusercontent.com/20211771/167213935-13efb00f-5964-4b5d-927a-79621e39ef88.png">

