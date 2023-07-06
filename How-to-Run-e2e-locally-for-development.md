We use cypress to run e2e locally - without okta or 

* Make sure you install all node and gradle dependencies for frontend, cypress, and backend

* Start `db`, `frontend`, and `backend` from the Intellij run menu

![image](https://github.com/CDCgov/prime-simplereport/assets/4952042/ff7dadae-5160-43df-b21a-9c47abd303f1)

* once started, Run the e2e is either open mode or headless more
  * `e2e local open`: this will open the UI for cypress, you will need to run the test sequentially since they depend on each other
  * `e2e local headless`: this will run e2e in headless more 

Note: some test fixtures require okta to pass, so there are some expected failures such as `08-account_creation.cy.js` but none of the other tests depend on it
