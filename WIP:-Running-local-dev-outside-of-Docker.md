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



