# Contributing

This page will eventually contain information on best practices to follow when contributing to the repository.

Check out the [Repository Guide](./Repository-Guide) to familiarize youself with each system component.

## Contributing to the Docs

When working on the documentation, your contributions should pass the markdownlint-ci2 engine, implemented by editor extensions such as [this one](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint) for Visual Studio Code.

### Edit from the Web

It's possible to edit the docs from the web on Github, but github won't put through the linter described above, so it is suggested you edit them locally.

### Local Copy of the Docs

The documentation repo is included as a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) to the main repository,
which means it should be cloned when you clone the repo.

To push changes to the submodule, you can open it as a repository from whatever git client you're using

- Github desktop: [Add it as an existing repository](https://stackoverflow.com/questions/60086154/how-can-i-push-my-submodules-from-github-desktop)
- Check the [git docs](https://git-scm.com/book/en/v2/Git-Tools-Submodules) for how to use it with git command line.
- In Sourcetree, it shows up on the right side and opens as another tab:
  ![Sourcetree](https://user-images.githubusercontent.com/25965766/213574381-410834ad-14fa-4158-897d-3b1c90773b75.png)
