# Clara: privacy policy

Last updated: December 20, 2026

Clara is a Forge app for Jira and Confluence, published by HACANA (SAS, SIREN 990 104 838, Mons-en-Barœul, France). It checks GitHub pull requests against Jira tickets and Confluence pages. This page explains what data it uses and where that data goes.

## Where data is stored

Clara has no server of its own. It runs on Atlassian Forge, and everything it keeps is stored in the Forge storage of your site (Forge Key-Value Storage and encrypted secret storage), managed by Atlassian. HACANA has no access to your data.

## Data Clara reads

- **Jira:** tickets of the projects you connect (summary, description, acceptance criteria, status, assignee, sprint) and the Atlassian account ID and display name of the people involved.
- **Confluence:** the pages you connect as specs, and the pages Clara writes.
- **GitHub:** for the repositories you connect, the pull requests (title, description, branch, changed files and diffs) and their commits (message, author name and e-mail, GitHub login). Access is read-only. The built-in demo reads only the public repository github.com/driftline-demo/juniper-backoffice, from data bundled in the app.

## Data Clara keeps

In your site's Forge storage:
- for each pull request: its title, link, ticket keys, the name and Atlassian account ID of its author, and Clara's analysis;
- drifts found and how your team triaged them;
- the working agreement of each project, including the GitHub-to-Atlassian identity mapping that your administrators enter or that people claim with "This is me";
- the webhook secret and the optional GitHub token of your site, encrypted.

Clara also writes comments, tickets and pages in your Jira and Confluence. They stay there like any other content.

## Data sent outside your site

- **GitHub API** (api.github.com): read-only requests to fetch pull request files and commits, and the `.clara.yml` and `CODEOWNERS` files of your repositories.
- **Forge LLM:** the analysis runs on Atlassian's Forge LLM service, inside the Atlassian platform. No other AI provider receives your data.

Clara sends no data to HACANA and uses no analytics or tracking.

## Retention and deletion

Data stays in your site's Forge storage while Clara is installed. When Clara is uninstalled, Atlassian deletes its Forge storage according to the Forge data retention rules. The "Forget the demo" button deletes the demo data at any time.

## Contact

For any question about this policy, open an issue on the repository where this page is published.
