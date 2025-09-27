# local-gitea

Local gitea + action runner example.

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
