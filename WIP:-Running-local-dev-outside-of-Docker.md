prereq
- postgreSQL
- ngnix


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




