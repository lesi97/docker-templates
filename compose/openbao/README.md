# Read an OpenBao secret from an existing container in Arcane

This walkthrough connects an existing app, called `myapp` here, to an OpenBao project on the same Docker host. The example reads the `password` field at `secret/apps/myapp/database`. Substitute your app name, KV v2 mount, secret path, and field as you go. You'll use Arcane to edit and deploy the projects and a shell on the Docker host to issue credentials and test the connection.

## 1. Check OpenBao and choose a secret

1. In Arcane, go to **Projects**, open your existing OpenBao project, and update its Compose file with [this template](docker-compose.yaml). Keep your existing storage and server settings. **Save** the project. If you changed server settings, apply them with **Up** and unseal OpenBao if prompted. When you're only adding `openbao-reader-setup`, saving the file makes that service available to the command in step 2.
2. In **Networks**, open `secrets` and confirm `openbao` is attached. The app needs to run on that same Docker host. It will use `http://openbao:8200` over the trusted `secrets` network. The template serves HTTP on that network. [Arcane Projects](https://getarcane.app/docs/docker/projects) · [Arcane Networks](https://getarcane.app/docs/docker/networks)
3. In the OpenBao web UI, open your **KV v2** engine. Pick an existing secret, or create a test secret at `apps/myapp/database` inside the `secret` mount with a `password` key and a disposable value. Enter the path relative to the mount. If you need a new engine at an unused path, an OpenBao administrator can enable one with `bao secrets enable -path=secret kv-v2`. [OpenBao KV v2](https://openbao.org/docs/secrets/kv/kv-v2/)

## 2. Issue the app's reader credentials

On the Docker host that runs OpenBao, change to the OpenBao project's directory shown in Arcane. Run this against the running, unsealed project:

```sh
docker compose run --rm --no-deps -e READER_APP=myapp openbao-reader-setup
```

Use `docker compose -p PROJECT_NAME run ...` if Arcane deployed the project under a different name from the directory. For an existing secret outside the example path, add `-e READER_KV_MOUNT=custom-kv -e READER_SECRET_PATH=existing/myapp/database` before `openbao-reader-setup`. The path is relative to the mount. By default the policy covers `apps/myapp` and its descendants. You can set `READER_SECRET_PATH=apps/myapp/database` to scope this example to the database secret and any descendants under that path.

Enter an OpenBao administrator token at the hidden prompt. The setup service prints a **Role ID** and **Secret ID**, then exits. Save those two values in separate files on the Docker host. For example, in Bash on a Linux Docker host with `sudo`:

```bash
sudo bash -c '
  set -eu
  umask 077
  install -d -m 0700 /srv/openbao-readers/myapp
  read -r -s -p "Role ID: " role_id; printf "\n"
  read -r -s -p "Secret ID: " secret_id; printf "\n"
  : "${role_id:?Enter the Role ID}" "${secret_id:?Enter the Secret ID}"
  printf "%s" "$role_id" > /srv/openbao-readers/myapp/role-id
  printf "%s" "$secret_id" > /srv/openbao-readers/myapp/secret-id
'
```

The files contain one value each without a trailing newline. Keep them outside Git and Arcane's `.env` editor. If the container reads files as a non-root user, give its host-mapped UID or GID read access to the two files while keeping access restricted to that workload and its administrators.

## 3. Test the read before changing the app

Run this on the same Docker host. It starts a temporary OpenBao CLI container, uses the app's credential files, and prints a success message after reading the requested field. If you used a different mount, path, or field, change the `bao kv get` arguments.

```sh
docker run --rm --network secrets --user 0:0 \
  --mount type=bind,source=/srv/openbao-readers/myapp/role-id,target=/run/secrets/openbao_role_id,readonly \
  --mount type=bind,source=/srv/openbao-readers/myapp/secret-id,target=/run/secrets/openbao_secret_id,readonly \
  -e BAO_ADDR=http://openbao:8200 --entrypoint /bin/sh openbao/openbao:2.7.3 -ec '
    token=$(bao write -field=token auth/approle/login \
      role_id=@/run/secrets/openbao_role_id \
      secret_id=@/run/secrets/openbao_secret_id)
    BAO_TOKEN="$token" bao kv get -mount=secret -field=password apps/myapp/database >/dev/null
    printf "%s\n" "OpenBao read succeeded"
  '
```

## 4. Connect the existing app in Arcane

If the app is a **Compose service**, open its existing project in **Projects**. Merge the settings below into its Compose file. Keep the app's image and existing settings. Keep every current network. If the app previously had no `networks` entry, add both `default` and `secrets` as shown so that it can still reach services on the project network. If it already declares its networks explicitly, append `secrets` to that list.

```yaml
services:
  myapp:
    image: myapp:tag # Keep the existing image.
    environment:
      BAO_ADDR: http://openbao:8200
    networks:
      - default
      - secrets
    secrets:
      - openbao_role_id
      - openbao_secret_id

secrets:
  openbao_role_id:
    file: /srv/openbao-readers/myapp/role-id
  openbao_secret_id:
    file: /srv/openbao-readers/myapp/secret-id

networks:
  secrets:
    external: true
```

For a **standalone container**, go to **Containers**, open the app, and choose **Edit**. Add `secrets` to its networks and add the two host credential files as read-only bind mounts at `/run/secrets/openbao_role_id` and `/run/secrets/openbao_secret_id`. Set the OpenBao address in the app's configuration. Applying the edit recreates the container. [Arcane Containers](https://getarcane.app/docs/docker/containers#edit-a-container) · [Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)

### Tell the app to fetch and use the password

- If the app supports OpenBao or Vault AppRole authentication, configure its integration with `http://openbao:8200`, the two files under `/run/secrets`, and the KV v2 mount, path, and field from step 1. Use the address setting documented by the app if it expects a variable other than `BAO_ADDR`.
- If the app expects a password in an environment variable and its image has `sh` and `bao`, use a startup script like the one below. Replace `DB_PASSWORD` with the variable the app reads. Mount the script read-only, set the entrypoint to `[/bin/sh, /path/in/container/start-with-openbao.sh]`, and set the command to the app's original executable or entrypoint followed by its original arguments. The script fetches the value at startup and passes it to the app process.

```sh
#!/bin/sh
set -eu

token=$(bao write -field=token auth/approle/login \
  role_id=@/run/secrets/openbao_role_id \
  secret_id=@/run/secrets/openbao_secret_id)
DB_PASSWORD=$(BAO_TOKEN="$token" bao kv get -mount=secret -field=password apps/myapp/database)
unset token
export DB_PASSWORD
exec "$@"
```

An app with its own HTTP client can also send the two credentials as JSON to `POST /v1/auth/approle/login`, then use the returned `auth.client_token` in the `X-Vault-Token` header on `GET /v1/secret/data/apps/myapp/database`. The value is under `data.data.password`. [AppRole API](https://openbao.org/api-docs/auth/approle/) · [KV v2 API](https://openbao.org/api-docs/secret/kv/kv-v2/)

Save the app config. For a Compose project, click **Up** to apply it. Check that the app starts and can use the credential, for example by confirming a successful database connection in the app's logs.

## Troubleshooting and rotation

| Symptom | Check |
| --- | --- |
| `openbao` does not resolve | In Arcane, check that both containers appear on the `secrets` network on the same host. |
| The network works but OpenBao reports it is sealed | Unseal the server, then rerun the read test. |
| AppRole login is rejected | Check that the files contain the matching IDs from the same setup run and that the Secret ID has not expired. |
| Login works but the read returns `403` | Compare the requested KV v2 mount and path with the scope assigned during setup. The reader only has access to known secret paths in that scope. |
| The smoke test works but the app cannot read the files | Check the app's runtime UID or GID and the permissions of both mounted files. |

Reader tokens last up to one hour. Long-running clients that fetch repeatedly should log in again when they need another token. The Secret ID expires after 30 days. Rerun the setup command for the same app and scope to issue a replacement, update its credential file, then recreate the app if the file was replaced on disk. An older Secret ID remains valid until it expires or is revoked. A startup script fetches the current secret the next time the app starts.
