## Intro
This page explains how to make requests to the GraphQL API using Insomnia.

## Prerequisites
- Install [Insomnia](https://insomnia.rest/download)

## Setup
### Add a new GraphQL request
<img width="390" alt="Screen Shot 2022-07-22 at 2 31 25 PM" src="https://user-images.githubusercontent.com/20211771/180514439-27d2bd30-9530-4bb2-bea1-dc155f9a0b56.png">

1. Click the + dropdown
2. Click "GraphQL Request"
3. Update the endpoint to be whatever your backend URL is + `/graphql`
  - e.g., if running the backend on `http://localhost:8080`, it would be `http://localhost:8080/graphql`
  - if running the backend on `https://localhost.simplereport.gov/api`, it would be `https://localhost.simplereport.gov/api/graphql`
  - if trying to make a GraphQL request against production, it would be `https://www.simplereport.gov/api/graphql`
4. Click the "Header" tab
5. Add a new header called `Content-Type` with a corresponding value of `application/json`
6. Add another new header called `Authorization` with a corresponding value of `Bearer ${access_token}` (follow [these steps](https://github.com/CDCgov/prime-simplereport/wiki/API-Testing-with-Insomnia#get-access_token-from-browser-local-storage) to get the `${access_token}` value)
7. Click on the "GraphQL" tab
8. Ensure it is a "POST" request

<img width="598" alt="Screen Shot 2022-08-18 at 6 34 20 PM" src="https://user-images.githubusercontent.com/20211771/185512966-79a2323d-6e50-4134-a70a-915069f11089.png">

9. Paste the following query and ensure you get a 200 response:
```
query {
	whoami {
		id
	}
}
```
10. You are ready to make requests to the GraphQL API!

### Get `access_token` from browser's local storage
- **NOTE**: You'll need to update the Bearer token periodically, as SimpleReport re-generates access tokens regularly for security purposes.
- Load the simplereport app in a web browser
   - The following will be instructions for a Chrome browser, but other browsers should be similar

- Open the dev tools for your browser (CMD + shift + I, or right click -> "Inspect")

- Follow steps 1 OR 2 below

**1. via the "Console" tab**
  - Click the "Console" tab
  - Run `localStorage.getItem("access_token")`
  - Copy the returned value without the beginning and ending quotes

**2. via the "Application" tab**
  - Click the "Application" tab
  <img width="195" alt="Screen Shot 2022-07-22 at 2 42 22 PM" src="https://user-images.githubusercontent.com/20211771/180516157-79efacdc-6cf9-4f2f-9d86-8799c3dec4c1.png">

  - Click "Local Storage" and click the URL where the frontend is running
  - Get the value of the key called `access_token`

## Common Issues
- If you see any errors saying it had issues loading the schema or something of that nature, try clicking the small `"schema" with a wrench button` and then click "Refresh Schema"
<img width="608" alt="Screen Shot 2022-08-18 at 4 17 56 PM" src="https://user-images.githubusercontent.com/20211771/185514514-80f039b3-6b83-4754-862f-70e17d37fa7e.png">

## Tips
### Environment Overrides
You may want to create "Environment Overrides" for your collection of requests, so you do not have to update the bearer token on each request manually. To do so, do the following:
1. Right-click your collection of requests in the sidebar, and that should open a dropdown
2. Click "Environment"

<img width="238" alt="Screen Shot 2022-08-18 at 6 56 49 PM" src="https://user-images.githubusercontent.com/20211771/185515170-22d1b43c-b0f0-401f-b185-f2e417064a05.png">

3. That should open up a pop-up called "Environment Overrides (JSON Format)"

<img width="779" alt="Screen Shot 2022-08-18 at 7 01 26 PM" src="https://user-images.githubusercontent.com/20211771/185515254-4b77364b-32a1-4e78-bb60-1f9a6e8a794a.png">

4. Here you can add any variables, for example
```
{
  "bearer": "[YOUR_TOKEN_HERE]"
}
```
5. Now you can use the variable in your requests.
<img width="595" alt="Screen Shot 2022-08-18 at 6 59 35 PM" src="https://user-images.githubusercontent.com/20211771/185514924-579ff42f-fe41-4ce4-b21a-bda986591fe4.png">


