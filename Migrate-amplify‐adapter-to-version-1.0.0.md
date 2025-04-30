# Migrate `amplify-adapter` to version 1.0.0

## Step 1: Install the new version

Use one of the following commands to install `amplify-adapter@1`:

```bash
npm install amplify-adapter@1
# or if you're using pnpm:
pnpm add amplify-adapter@1
```

## Step 2: Edit the `amplify.yml` file

Replace the current content (example with v0.2.0):

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - 'npm i'                  
    build:
      commands:
        - 'npm run build'
        - 'cd build/compute/default/'    # DELETE
        - 'npm i --omit=dev'             # DELETE
  artifacts:
    baseDirectory: build
    files:
      - '**/*'
  cache:
    paths:
      - node_modules/**/*
```


With the following configuration compatible with `pnpm` and `amplify-adapter@1`:

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - 'corepack enable' #ADD THIS COMMAND IF USING PNPM, YARN
        - 'pnpm install --frozen-lockfile'
    build:
      commands:
        - 'pnpm run build'
  artifacts:
    baseDirectory: build
    files:
      - '**/*'
  cache:
    paths:
      - node_modules/**/*
```

> 💡 **Note**: Using `corepack enable` is necessary when working with `pnpm` to ensure it is available in the Amplify environment.

 