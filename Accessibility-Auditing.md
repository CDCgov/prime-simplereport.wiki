# Using Automated Methods to keep SimpleReport Accessible

Accessibility is a primary concern in keeping SimpleReport available and delightful to all users. SimpleReport uses a combination of methods to ensure the application satisfies accessibility requirements. These include:
- Manual audits with a variety of tools
- [Lighthouse](https://github.com/GoogleChrome/lighthouse/#lighthouse-------) page testing
- Automated user flow tests, utilizing [cypress axe](https://www.npmjs.com/package/cypress-axe)

## ✌️ Manual Audits

Manual audits are a good way to confirm that automated testing is catching errors properly, and to test accessibility implementation locally. This can be done with the official [Axe toolkit from Deque](https://www.deque.com/axe/), which can be run manually as a [browser dev tools extension](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd?utm_source=deque.com&utm_medium=referral&utm_campaign=axe_hero) or utilized to run automated guided tests as well.

Other useful browser extensions for local testing:
- [ARIA dev tools](https://chrome.google.com/webstore/detail/aria-devtools/dneemiigcbbgbdjlcdjjnianlikimpck)

## 💡 Lighthouse Testing

### Background

[Lighthouse](https://developer.chrome.com/docs/lighthouse/) is an open-source tool developed by google to improve the quality of web apps. While there are 5 categories that can be audited with Lighthouse testing, SimpleReport utilizes only the accessibility and performance categories. Lighthouse audits run on a provided url (or list of urls), and return results for the specified page. The accessibility results do not seem to be as granular as Axe tests, but provide an easy way to catch egregious regressions in the app. Currently, we run Lighthouse audits on every PR.

Note that Lighthouse provides two tools for running Lighthouse tests, [`lighthouse`](https://github.com/GoogleChrome/lighthouse/#lighthouse-------), which is a CLI tool, and [`lighthouse-ci`](https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/getting-started.md#overview) (aka `lhci`), which is another CLI tool optimized for CI configuration. SimpleReport utlilizes `lighthouse-ci` for testing in CI/CD pipelines. See SimpleReport's [Github action](https://github.com/CDCgov/prime-simplereport/blob/main/.github/workflows/lighthouse.yml) and [configuration](https://github.com/CDCgov/prime-simplereport/blob/main/lighthouserc.yml) for Lighthouse.

### Resources

- [`lighthouse-ci` configuration](https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md#configuration)
- [`lighthouse` cli options](https://github.com/GoogleChrome/lighthouse/#cli-options), which can be added to settings in `lighthouse-ci` configuration

## 🔁 e2e Testing

### Background

SimpleReport utilizes the [cypress-axe](https://www.npmjs.com/package/cypress-axe) and [axe-core](https://www.npmjs.com/package/axe-core) npm packages to configure accessibility testing in cypress e2e tests. The axe tests reliably catch errors and produce few to no false positives. These tests are run on each PR in the CI/CD pipeline, and can also be run locally. See the [Cypress wiki page](https://github.com/CDCgov/prime-simplereport/wiki/Cypress).

To test the accessibility on a page, after visting a page with `cy.visit()`, simply inject axe and check accessibility, like so:
```
cy.injectAxe();
cy.checkA11y();
```

The Deque blog has [a good blog post](https://www.deque.com/blog/how-to-test-for-accessibility-with-cypress/) for setting up axe in cypress.

It is possible, though generally not recommended, to exclude components or set rules to ignore certain errors. See the [official GitHub repo docs](https://github.com/component-driven/cypress-axe#cychecka11y) and this [helpful blog](https://timdeschryver.dev/blog/setting-up-cypress-with-axe-for-accessibility).

Gotchas - When adding accessibility checks in cypress, it's best to wait to call `cy.checkA11y()` until you confirm the page has loaded, otherwise the check may fail in unexpected and incorrect ways. The checks are most reliable directly after an assertion like `.get` or `.contains` that does not additionally do an action (like a `.click`) that changes the page.

Also worth noting, because cypress will retry a test if it fails, note that when it re-runs after an accessibility failure, the second run will likely fail for a different reason.

### Resources
- [Setting up cypress with axe for accessibility](https://timdeschryver.dev/blog/setting-up-cypress-with-axe-for-accessibility)
- [Deque - How to test for accessibility with cypress](https://www.deque.com/blog/how-to-test-for-accessibility-with-cypress/)

## 🔖 Other Resources

For the future... There are a variety of other ways to implement automated accessibility testing. [This article](https://www.adrianbolonio.com/blog/accessibility-github-actions) outlines a few options for GitHub actions.



