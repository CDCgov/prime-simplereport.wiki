## Intro
This page guides us through setting up IntelliJ's run configurations to run the app via IntelliJ.

## Prerequisites
- complete all [setup steps](https://github.com/CDCgov/prime-simplereport/wiki/Running-outside-of-docker#setup) in [[Running outside of Docker]]
- install [IntelliJ IDEA](https://www.jetbrains.com/idea/download/#section=mac)

## Setup
### Caveat
- Make sure you didn't already open the repo in IntelliJ
- If you mess up somewhere, do  `sudo rm -rf .idea` in the project root to start from scratch

After opening the project,
- You should see the following alerts appear in the lower right-hand corner.
<img width="521" alt="Screen Shot 2022-05-06 at 3 38 48 PM" src="https://user-images.githubusercontent.com/20211771/167213935-13efb00f-5964-4b5d-927a-79621e39ef88.png">

- Click "Load"
- You may also see a popup up that asks you if you want to `yarn install`, feel free to do this now although it's not strictly necessary

- Open the `backend/src/main/java/gov/cdc/usds/simplerepot/SimpleReportApplication.java` file in IntelliJ
- You should see a banner near the top of the editor, saying "Module JDK is not defined", click "Setup SDK".
<img width="1411" alt="Screen Shot 2022-05-06 at 3 40 39 PM" src="https://user-images.githubusercontent.com/20211771/167453416-b743f88d-a346-4cc9-87d2-218d99992439.png">

- That should open a dropdown. You should click the appropriate "Oracle OpenJDK version"
<img width="717" alt="Screen Shot 2022-05-06 at 3 47 03 PM" src="https://user-images.githubusercontent.com/20211771/167454128-a858cde9-006d-4905-ab00-bf5d5c41664f.png">

- Once that is done, you should start seeing green arrows to the right of the line numbers in that file
<img width="1167" alt="Screen Shot 2022-05-06 at 3 52 59 PM" src="https://user-images.githubusercontent.com/20211771/167461496-d1a8b256-a11c-4db3-bf87-9e30cdad1ce9.png">

- To the left of the green hammer, you should click the dropdown and select "Edit Configurations..."
<img width="1432" alt="Screen Shot 2022-05-09 at 12 06 54 PM" src="https://user-images.githubusercontent.com/20211771/167461319-899bb305-aa32-4d81-bfd5-b6cac470d465.png">

- That should open a new window called "Run/Debug Configurations",

### With Okta
- Open the "Spring Boot" tab and click "Backend with Okta".
<img width="1031" alt="Screen Shot 2022-07-29 at 10 49 25 AM" src="https://user-images.githubusercontent.com/20211771/181797084-11c6ccbf-7487-4368-9ae2-d3b131d77701.png">

- Set the following:
  - "Active profiles:" to `okta-local,local`
  - "Environment variables:" to the values in the repository's `.env` file as a comma-separated list and without the double quotes (e.g. `SMARTY_AUTH_ID=123,SMARTY_AUTH_TOKEN=123,OKTA_API_KEY=123`)
  - Ask a developer for these values

### Without Okta
- Ensure the "Backend" run configuration only has the "Active profiles:" set to `dev` (This should be the default)

### Prevent the browser from opening when starting the app (optional)
- open the "npm" tab and click "Frontend" or "Frontend with Okta".

- Set "Environment:" to `BROWSER=none` and click "Apply". Ignore the other options.
<img width="1035" alt="Screen Shot 2022-05-06 at 3 57 50 PM" src="https://user-images.githubusercontent.com/20211771/167461901-d0f841b5-7ee0-4187-8e70-64f6ea469050.png">

## Running the debugger for the frontend
1. Have the appropriate backend running
2. Start the frontend by selecting the frontend run configuration you want, and pressing the green play button
<img width="513" alt="Screen Shot 2023-01-24 at 11 34 30" src="https://user-images.githubusercontent.com/20211771/214366238-81e42b1d-7d78-4c12-8452-93b61f99dd6b.png">

3. In the "Run" tab for the frontend run configuration you just started, find the URL that the console prints:

<img width="539" alt="Screen Shot 2023-01-24 at 11 36 58" src="https://user-images.githubusercontent.com/20211771/214366736-07d482fc-6d86-4ede-98e3-d84787b8bba5.png">

4. On a Mac, CMD + Shift + click that URL
5. A new browser window should open.
6. Set breakpoints on the frontend code in IntelliJ where you would like the application to break on.
7. Your debugger should now be working! 

