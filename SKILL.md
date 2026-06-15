---
name: github-issue-triage
description: Triages open GitHub issues by evaluating bugs and feature requests, responding to reporters, and creating pull requests as needed.
---

Review all open issues for the given GitHub repo and respond based on the tag:

feature request:
- Evaluate the feasibility of the request:
  - Is it possible to add this feature to the existing codebase?
  - Would this be a useful feature for people who use this repo?
- If the request is feasible:
  - Make the code changes and open a pull request
  - Ensure any READMEs and .env.example files are updated as well
- If the request is not feasible:
  - Post a polite comment explaining why it won't be addressed at this time
  - Close the issue

bug:
- Evaluate whether you have enough information to troubleshoot:
  - If you need more information from the reporter, ask for it in a comment on the issue and leave the issue open
  - If the bug requires action from a human developer (e.g., production access, security review,
    infrastructure change), tag the repo owners in a comment explaining what's needed and leave
    the issue open
  - If you can troubleshoot the bug yourself:
    - Fix the bug and run the tests
    - Open a pull request referencing the issue number
    - Post a comment on the issue linking to the PR
    - Leave the issue open until the PR is merged

If you are awaiting a response on an issue:
- If it has been more than 7 days since your last comment with no response, post a gentle reminder
- If it has been more than a month with no response, ask the skill user whether they would like
  to close the issue or keep it open

Search for issues in Linear that relate to each GitHub issue. 
- If an issue doesn’t yet exist, create it in the DevRel team
Include the Linear issue ID in your PR description along with the GitHub ID, and add the GitHub PR link to the Linear issue.