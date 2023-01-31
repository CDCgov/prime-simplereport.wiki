## Intro
This page helps guide us through setting up Nginx to run locally. This is optional to develop locally. (This setup may be needed to run the E2E tests in Docker. Editor's note: need to check this)

## Prerequisites
- Install ngnix ([Homebrew](https://formulae.brew.sh/formula/nginx))

## Setup
1. Copy the repo's `nginx/default.conf` file into your local nginx servers directory. This may look something like:
```
cp nginx/default.conf /usr/local/etc/nginx/servers/default.conf
```

2. In the newly copied `/usr/local/etc/nginx/servers/default.conf` update any usage of
- `http://frontend:3000` to `http://localhost:3000`
- `http://backend:8080` to `http://localhost:8080`

3. Copy the `certs` directory to your local Nginx directory. This may look something like:
```
cp -r certs /usr/local/etc/nginx
```

4. Open your local `nginx.conf` file in the editor of your choice.
```
vi /usr/local/etc/nginx/nginx.conf
```

5. In your local `nginx.conf` file, comment out the entire `server` block that is listening on port `8080`. For example, the server block may look something like:
```
server {
   listen        8080;
   server_name   localhost;
   ...
   ... 
}
```
6. You should now be able to start Nginx. Run `sudo nginx`. If you need to stop it, run `sudo nginx -s stop`.

7. Create a '.env.local` file (if you don't have it already) in the repo's `frontend/src` directory
```
touch frontend/src/.env.local
```

8. Copy and save the content below into that newly created file:
```
REACT_APP_BASE_URL=https://localhost.simplereport.gov
REACT_APP_BACKEND_URL=https://localhost.simplereport.gov/api
PUBLIC_URL=/app/
REACT_APP_OKTA_ENABLED=true
REACT_APP_DISABLE_MAINTENANCE_BANNER=true
```

9. You should now be able to run the app and access the app via `https://localhost.simplereport.gov`

## Caveat
- You may be unable to access the patient experience routes `/pxp` using this setup.