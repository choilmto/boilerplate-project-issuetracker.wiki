1. Fork repo
2. Setup branch protection rules on gomix
  * require status checks to pass before merging
  * require branches to be up-to-date before merging
  * require linear history
  * include administrators
3. Only allow rebase merging
4. Restrict pushing onto `gomix` and `master` using `git config branch.[default branch].pushRemote no_push`
5. Clone repo locally
  * choose a version of node with nvm
  * change node engine specified in `package.json`
  * run `npm install`
  * run `heroku local`
  * setup `.gitignore`
6. Setup Heroku app and automated deployment
7. Install linters and prettier
8. Setup Dockerfile
9. Setup GitHub Action
10. Setup Heroku.yml manifest
11. Migrate to TypeScript
12. Set up in-memory server for developing
13. Setup logger