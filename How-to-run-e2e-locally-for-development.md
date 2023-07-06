We use cypress to run e2e locally - without okta or 

* Make sure you install all node and gradle dependencies for `frontend`, `cypress`, and `backend`

* Start `db`, `frontend`, and `backend` from the Intellij run menu

<img src="https://github.com/CDCgov/prime-simplereport/assets/4952042/ff7dadae-5160-43df-b21a-9c47abd303f1" alt="drawing" width="300"/>


* once started, run the cyress in either open or headless mode
  * `e2e local headless`: this will run e2e in headless mode (like how ci runs it)
  * `e2e local open`: this will open the UI for cypress, you will need to run the tests sequentially since they depend on each other
![image](https://github.com/CDCgov/prime-simplereport/assets/4952042/d2d78705-a918-4821-8069-4d6096d87bd9)
 

**Note:** some test fixtures require okta to pass, so there are some expected failures such as `08-account_creation.cy.js` but none of the other tests depend on it

