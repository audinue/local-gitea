# local-gitea

Local gitea + action runner example.

Article: https://dev.to/audinue/gitea-action-runner-on-localhost-full-setup-guide-for-developers-4jkh

## Step 1

```shell
docker compose up -d
```

## Step 2

Replace `<registration-token>` in `token.txt`.

## Step 3

```shell
docker compose restart gitea-runner
```

## Step 4

Test `workflow-example`.
