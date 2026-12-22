# Contributing to Project

Thank you for contributing to the project. Your contributions will help us take the project to the next level.

This project adheres to the Contributor Covenant code of conduct. Your contribution implies that you have read and agree to this policy. Any behavior that undermines the quality of the project community, including this policy, will be warned or restricted by the maintainers.

## Issues

Issues can be created on the following page: https://github.com/jooy2/vitepress-sidebar/issues

Alternatively, you can email the package maintainer. However, we prefer to track progress via GitHub Issues.

When creating an issue, keep the following in mind:

- Please specify the correct category selection based on the format of the issue (e.g., bug report, feature request).
- Check to see if there are duplicate issues.
- Describe in detail what is happening and what needs to be fixed. You may need additional materials such as images or video.
- Use appropriate keyword titles to make it easy for others to search and understand.
- Please use English in all content.
- You may need to describe the environment in which the issue occurs.

## How to contribute (Pull Requests)

### Write the code you want to change

Here's the process for contributing to the project:

1. Clone the project (or rebase to the latest commit in the main branch)
2. Install the package (if the package manager exists)
3. Setting up lint or code formatter in the IDE (if your project includes a linter) and installing the relevant plugins. Some projects may use specific commands to check rules and perform formatting after module installation and before committing.
4. Write the code that needs to be fixed
5. Update the documentation (if it exists) or create a new one. If your project supports multilingual documentation, update the documentation for all languages. You can fill in the content in your own language and not translate it.
6. Add or modify tests as needed (if test code exists). You should also verify that existing tests pass.

### Write a commit message

While we don't have strict restrictions on commit messages, we recommend that you follow the recommendations below whenever possible:

- Write in English.
- Use the ` symbol to name functions, variables, or folders and files.
- Use a format like `xxx: message (fixes #1)`. The content in parentheses is optional.
- The message includes a summary of what was modified.
- It's a good idea to separate multiple modifications into their own commit messages.

It is recommended that you include a tag at the beginning of the commit message. Between the tag and the message, use `: ` between the tag and the message.

tags conform to the ["Udacity Git Commit Message Style Guide"](https://udacity.github.io/git-styleguide). However, you are welcome to use tags not listed here for additional situations.

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Changes to documentation
- `style`: Formatting, missing semicolons, etc.; no code change
- `refactor`: Refactoring production code
- `test`: Adding tests, refactoring test; no production code change
- `chore`: Updating build tasks, package manager configs, etc.; no production code change

Informal tags:

- `package`: Modifications to package settings, modules, or GitHub projects
- `typo`: Fix typos

### Create a pull request

When creating a pull request, keep the following in mind:

- Include a specific description of what the modification is, why it needs to be made, and how it works.
- Check to see if there are duplicate pull requests.
- Please use English in all content.

Typically, a project maintainer will review and test your code before merging it into the project. This process can take some time, and they may ask you for further edits or clarifications in the comments.

## Use of AI

Parts of the code, tests, and documentation of this project are written with the help of AI tools. The maintainer reviews every change before it is released.

You may use AI tools for your contribution as well. Whatever tool you use, you are the author of what you submit, so please follow these rules.

### Code

- Review and test the change yourself before you open a pull request. You should be able to explain every part of it.
- Keep a pull request to one purpose, and leave out unrelated fixes and refactoring. Open an issue first if the change is large or adds a feature.
- Submit only what you have the right to publish under the MIT license of this project. Rewriting someone else's code with AI does not make it yours.
- If AI wrote a substantial part of the change, say so in the pull request description, together with how you checked it.

### Issues, descriptions, and comments

- Write briefly and in your own words. You may use AI to translate into English or to correct grammar.
- Reproduce a bug or a security problem yourself before you report it, even if an AI tool found it.
- Answer review comments yourself.

Apart from the bots the maintainer has set up, issues and pull requests created automatically without a person checking them are not accepted. A contribution that does not follow these rules may be closed without a detailed review.

## Releasing

This section is for the maintainers. A release is published by the [`release`](.github/workflows/release.yml) workflow, never from a local machine, so that every version on npm carries a provenance statement that ties it to its commit.

1. Write the version in `package.json` and `package-lock.json` with `npm version <version> --no-git-tag-version`.
1. Rename the `vNext (2026--)` section of `CHANGELOG.md` to the version and the release date, such as `1.41.0 (2026-10-26)`.
1. Commit both as `package: bump version to <version>` and push it to `main`.
1. Run the `release` workflow on `main` with the version, from the Actions tab or with `gh workflow run release.yml -f version=<version>`.

The workflow checks that `package.json` and `CHANGELOG.md` agree on the version and runs the tests. It then publishes the package to npm, and creates the tag and the GitHub release. The release notes are the section of `CHANGELOG.md` for that version, and the package npm serves is attached to the release. A run that fails after a step has finished can be run again, because a version that is already on npm or already released is skipped.

npm trusts the workflow through OIDC, so no npm token is stored in the repository. This needs a trusted publisher that is set once on npmjs.com, in the settings of the `vitepress-sidebar` package:

- Publisher: GitHub Actions
- Organization or user: `jooy2`
- Repository: `vitepress-sidebar`
- Workflow filename: `release.yml`
- Environment name: `npm`

The `npm` environment is created in the GitHub repository the first time the workflow runs. Add required reviewers to it in the repository settings to approve each publish by hand. Once the workflow has published a version, the publishing access of the package can be set to require two-factor authentication and disallow tokens, so that nothing but the workflow can publish.
