## Creating an issue

Please take a look at the issue templates in the [issue section](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/issues)!

## Branch naming

We'll follow the default convention of using: `<issue-number>-<name>`

An easy way is to use the built in **Create a branch** button in each GitHub issue which automatically names and creates a branch for you. 

<img width="300" src="https://github.com/user-attachments/assets/d9214a1c-84bd-41d0-8ee8-c3c02bf0f0d5"/>

Alternatively, you may use the command line commands to create a new branch:
```bash
git checkout master
git pull
git checkout -b <branch name>
```

## Pull requests
You must create a pull request whenever you'd like to merge to the `main` branch. This makes sure that required workflows are completed to ensure a healthy `main` branch. This also allows for reverts in the case of an accidental merge. 

### Commit guidelines

For good practice, it is recommended to use semantic commit messages, you can read more about them [here](https://sparkbox.com/foundry/semantic_commit_messages)

### Code review

Always request a code review prior to merging to `main`! This ensures that any spottable errors are caught before they are merged. 

Anyone is welcome to review code although please ensure that you are respectful to other developers!

### Merging

Please only merge the PR if you have the leading contributions, this ensures the merge credit goes towards you. 

## Keeping a Clean Codebase

We are using [`eslint`](https://eslint.org/docs/latest/) and [`prettier`](https://prettier.io/docs/) to ensure that our code is consistent and free of common errors. Your code will be checked against the guidelines in the `CI-Pipeline` process so it is recommended to have those plugins installed. 

**Documentation:**

Strongly encourage everyone to use [`JSDoc`](https://jsdoc.app/), this ensures that other developers are able to understand your code. An example here:

```ts
/**
 * Adds two numbers together
 * @param {number} a - The first number
 * @param {number} b - The second number
 * @returns {number} The sum of the two numbers
 */
export const add = (a: number, b: number) => a + b
```