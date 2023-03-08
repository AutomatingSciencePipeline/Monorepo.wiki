# Helpful Links for Understanding Continuous Integrations

## Setting up a CI

Understanding GitHub Actions: [GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)

Building CI for Python: [Python CI](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python)

Building CI for Node: [Node CI](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-nodejs)

How to add a working directory: [Working Directory link](https://stackoverflow.com/questions/58139175/running-actions-in-another-directory)

Adding Secrets to repository: [Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository)

* Secrets are necessary for the .env file so that it is not publicly accessible, since it is necessary for the Python CI to run

Example on using GitHub Secrets: [Using Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#using-encrypted-secrets-in-a-workflow)

Adding Linting to CI Runs: [Adding Linting](https://pylint.readthedocs.io/en/v2.16.1/user_guide/configuration/all-options.html#fail-on)

* The pylint docs provide examples of the many tools available for linting with pylint
* Docs for ESLint [Docs](https://eslint.org/docs/latest/use/configure/parser)
* **Important Note** do not use the keyword `find` for looping through files. Doing so allows for files to be wrongfully allowed/ignored. More info [here](https://stackoverflow.com/questions/9612090/how-to-loop-through-file-names-returned-by-find).
