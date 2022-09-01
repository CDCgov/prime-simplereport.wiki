## Code Review / PR Philosophy 

SimpleReport's code review culture seeks to ensure we merge high quality code quickly. Every developer use their discretion to balance the needs of quality and speed when working against timelines and product goals. To help with this, below are some heuristics the team has found useful over time. Many of these are adapted / stolen directly from [Google's engineering practices blog](https://google.github.io/eng-practices/review/reviewer/)

1. Reviewers should favor approving a PR once it is in a state where it definitely improves the overall code health of the system being worked on, even if the PR isn’t perfect. Substance should always take precedence over style, understanding that style comments are welcome as long as they are [denoted as non-blocking / nits](https://google.github.io/eng-practices/review/reviewer/standard.html#:~:text=Reviewers%20should%20always%20feel%20free%20to%20leave%20comments%20expressing%20that%20something%20could%20be%20better%2C%20but%20if%20it%E2%80%99s%20not%20very%20important%2C%20prefix%20it%20with%20something%20like%20%E2%80%9CNit%3A%20%E2%80%9C%20to%20let%20the%20author%20know%20that%20it%E2%80%99s%20just%20a%20point%20of%20polish%20that%20they%20could%20choose%20to%20ignore).
1. Use code reviews to spread knowledge about the codebase, best practices, and other learnings around. Leaving comments directly on production code is an important medium for learning, so use it liberally!
1. Code reviews should be done quickly so as to optimize the overall velocity of the development team, even if it comes at the cost of individual developer velocity. This optimization ensures the _team_ is shipping high-quality software as fast as possible. The below list is how you should prioritize your time. 
    1. Pages / on call escalations (if on call)
    1. Code review 
    1. Writing new code 
    1. Support escalations (?)
1. If a higher priority item comes in while you're in the middle of a focused task, the above list doesn't mean you should interrupt yourself (unless it's an urgent on-call page). Instead, finish what you're working on and prioritize the _next_ task (eg after lunch, a meeting, or a break) according to the above ordering. 
1. **Code review should take should be one business day**, ie "first thing in the morning" if a PR review comes in at the end of a day. Note this refers to how long individual reviews come in, and not the entire process of moving a PR from open to merged.
1. Below is a summary of items for what to look for when doing a code review, taken from [this page](https://google.github.io/eng-practices/review/reviewer/looking-for.html).
  In doing a code review, you should make sure that:
    - The code is well-designed.
    - The functionality is good for the users of the code.
    - Any UI changes are sensible and look good.
    - Any parallel programming is done safely.
    - The code isn’t more complex than it needs to be.
    - The developer is solving present, existing problems and not future, non-existing problems (ie the code isn't "over-engineered").
    - Code has appropriate unit tests.
    - Tests are well-designed.
    - The developer used clear names for everything.
    - Comments are clear and useful, and mostly explain why instead of what.
    - If the code introduces new processes and/or are major architecture changes that they're documented in the wiki or under the [Architecture Decision Record page](https://github.com/CDCgov/prime-simplereport/wiki/Architectural-Decision-Records).
    - The code conforms to our style guides.
    Make sure to review every line of code you’ve been asked to review, look at the context, make sure you’re improving code health, and compliment developers on good things that they do.

Further reading is available below:
  - [How to make your code reviewer fall in love with you](https://mtlynch.io/code-review-love/)
 
## Tactical details

The convention for branch naming on this project is `{firstName}/{ticketNumber}-{short-description}`. This makes it easier for other developers to find your changes.

If you're merging large or complex changes, it is strongly recommended that you smoke test them in `dev`, `test`, or `pentest`. This wiki page ([[Deploy]]) provides more information about how to deploy your changes.

These three environments are roughly the same, with small configuration changes between each. This wiki page ([[Cloud Environments]]) provides more information about the different environments,

For all changes, please ensure the PR checklist is completed before sending out for review. If you're making UI changes, make sure to screenshot and get approval from a designer or product manager, in addition to engineers.

We require two reviewers per changeset, and you cannot merge until all comments have been reviewed.