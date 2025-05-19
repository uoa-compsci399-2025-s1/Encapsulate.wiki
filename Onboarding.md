As this project is very well managed, it is likely that there will be a new development team added to this project in the future. Here are the detailed instructions of setting up the Node.js runtimes, as well as any engines. 

# Getting Started

## Cloning the Repository

You'll need to have [git installed](https://git-scm.com). You can check this by running:

```bash
git --version
```

To clone this project:

**HTTP:**

```bash
git clone https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8.git
```

**SSH:**

```bash
git clone git@github.com:uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8.git
```

## Installing Node.js and PNPM

**We are using Node version `v22.14.0` LTS**

It is recommended to use Volta or NVM to manage your Node version. You can install it here:

- [Volta](https://docs.volta.sh/guide/getting-started#windows-installation)
- [NVM](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)

To install the pinned version of Node.js, we use a `.nvmrc` file and `package.json` to keep track of it. Run the following commands to install the version of Node:

**NVM:**

```bash
nvm install
nvm use
```

**Volta:**

```bash
volta install node
```

To install the pinned engine versions:

```bash
corepack enable
```

## Running the Development Server

Ensure you have the correct secrets set.

```bash
pnpm dev
```
