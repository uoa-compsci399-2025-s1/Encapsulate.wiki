## How to contribute

As this repository is a student lead repository, everyone will be new and learning. This indicates that we are prone towards making errors. That being said, it is still strongly recommended to ensure a clean and tidy workspace for all of us. This means to please take the effort to research any questions that are easy to find online, or to use [StackOverflow](https://stackoverflow.com), there are many links and resources in the other sections if this Wiki! 

## Creating an issue

Please take a look at the issue templates in the [issue section](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/issues)!

### Branch naming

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

You must create a pull request whenever you'd like to merge to the `main` branch. This makes sure that required workflows are completed to ensure a healthy `main` branch. This also allows for reverts in the case of an accidental merge. Please **only merge if all your checks pass**. 

### Commit guidelines

For good practice, it is recommended to use semantic commit messages, you can read more about them [here](https://sparkbox.com/foundry/semantic_commit_messages)

### Code review

Always request a code review prior to merging to `main`! This ensures that any spottable errors are caught before they are merged. 

Please review your code first, and reduce the amount of Copilot usage, this is because Copilot may copy and code smells that you have generated along the lines. Only use AI when you are confident in your code. 

Anyone is welcome to review code although please ensure that you are respectful to other developers!

As for code reviewing, your only purpose is to review the other persons code, please don't click update branch, or merge!

### Merging

Please only merge the PR if you have the **leading contributions**, this ensures the merge credit goes towards you. 

Also please ensure your branch is up to date! You can do this either by pressing the `Update branch` button on an outdated Pull Request, or you can run the following commands:

1. git fetch origin main:main (update branch to latest)
2. git merge main
3. Run codegen commands (`pnpm generate:types`)
4. Commit and Push

## Keeping a Clean Codebase

We are using [`eslint`](https://eslint.org/docs/latest/) and [`prettier`](https://prettier.io/docs/) to ensure that our code is consistent and free of common errors. Your code will be checked against the guidelines in the `CI-Pipeline` process so it is recommended to have those plugins installed. 

Also please follow the following convention when making folders or files. 

For folders, please use `kebab-case`, and as for files, please use `PascalCase`. 

**Documentation:**

Strongly encourage everyone to use [`JSDoc`](https://jsdoc.app/), this ensures that other developers are able to understand your code. An example here:

```ts
/**
 * Adds two numbers together
 *
 * @param {number} a The first number
 * @param {number} b The second number
 * @returns The sum of the two numbers
 */
export const add = (a: number, b: number) => a + b
```

## Testing

### Client

We are using Storybook for visual testing, this allows for an approach towards modular components and makes testing a lot easier. Storybook lets us run a seperate test server (which runs locally) that allow us to view mocked pages, variations of components, and visually test our frontend without haven't to run the development server. This can be done with the `*.story.tsx` naming scheme. An example below was taken from the [official docs](https://storybook.js.org/docs/get-started/setup)

```ts
import type { Meta, StoryObj } from '@storybook/react';

import { YourComponent } from './YourComponent';

//👇 This default export determines where your story goes in the story list
const meta: Meta<typeof YourComponent> = {
  component: YourComponent,
};

export default meta;
type Story = StoryObj<typeof YourComponent>;

export const FirstStory: Story = {
  args: {
    //👇 The args you need here will depend on your component
  },
};
```

### Server

We are using `Vitest` to test most of our logic. This indicates that we will need to test our services, endpoints, and any other layer that may contain logic.

For tests, we should follow the `*.test.ts*` scheme, and as for mocks, we should follow the `*.mock.ts` scheme. 

> [!NOTE]
> You no longer need to import the `vitest` methods such as `it`, `describe`, `expect`, etc. This has been handled in the TS config. 