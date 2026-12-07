# sync-branches

GitHub Action to sync one branch when another is updated.

## Inputs

### `GITHUB_TOKEN`

**Required** The token to be used for creating the pull request. Can be set to the one given for the workflow or another user.

### `FROM_BRANCH`

**Required** The branch you want to make the pull request from.

### `TO_BRANCH`

**Required** The branch you want to make the pull request to.

### `REQUIRED_LABEL`

**Required** The label your workflow runs on. The action removes it from the pull request, and stops without syncing if it cannot remove it.

### `NEW_BRANCH_SUFFIX`

Suffix for the new branch.

Default: `dev`

### `PULL_REQUEST_TITLE`

What you would like as the title of the pull request.

Default: `sync: {FROM_BRANCH} to {TO_BRANCH}`

### `PULL_REQUEST_BODY`

What you would like in the body of the pull request.

Default: `sync-branches: New code has just landed in {FROM_BRANCH} so let's bring {TO_BRANCH} up to speed!`

### `PULL_REQUEST_IS_DRAFT`

Set to `true` for the pull request to be opened as a draft.

Default: `false`

## Outputs

### `PULL_REQUEST_URL`

Set to the URL of either the pull request that was opened by this action or the one that was found to already be open between the two branches.


### `PULL_REQUEST_NUMBER`

Pull request number from generated pull request or the currently open one

## Example usage

To open a sync pull request to `develop` when someone adds the "Push to Development" label to a pull request:

```YML
name: Sync
on:
  pull_request:
    types:
      - labeled

jobs:
  sync-branches:
    if: ${{ github.event.label.name == 'Push to Development' }}
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - name: Opening pull request
        id: pull
        uses: humanmade/sync-branches@2.0.0
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          FROM_BRANCH: ${{ github.head_ref }}
          TO_BRANCH: develop
          REQUIRED_LABEL: Push to Development
```

Version 2.0.0 runs on Node 24, so a self-hosted runner needs a runner release that supports Node 24.
