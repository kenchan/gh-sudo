# gh-sudo

A [gh](https://cli.github.com/) extension that runs **one** gh command with temporarily elevated OAuth scopes, and
always puts your original token back afterwards.

```sh
gh sudo -s admin:org -- api -X PUT /orgs/my-org/actions/permissions --input body.json
gh sudo -s delete_repo -- repo delete owner/repo
```

`gh sudo` adds the scopes with `gh auth refresh` (one browser approval), runs the command, and writes your original
token back with `gh auth login --with-token`, also when the command fails or is interrupted.

## Install

```sh
gh extension install kenchan/gh-sudo
```

## Usage

```
gh sudo -s <scopes> [flags] -- <gh command>

  -s, --scopes     Comma separated scopes to add for this command (required)
  -h, --hostname   The GitHub host (default: the default host of gh)
  -u, --user       Expected active account; gh sudo fails if it is not active
  -c, --clipboard  Copy the one-time device code to the clipboard
```

The exit status is the command's. A failed restore never exits with 0; if it happens, run `gh auth login -h <host>`.
A signal caught while restoring makes it `128 + signal`.

`gh sudo` refuses to run when a `GH_TOKEN`-style variable is set, the account is not the active one, the token is not
in the keyring or is an expiring token, the command is `gh auth`, or another `gh sudo` is running for the host.

## Caveats

- **The elevated token stays valid on GitHub.** gh's OAuth tokens do not expire, and `gh auth refresh` never revokes
  the old token, so `gh sudo` (like `gh auth refresh -r`) only removes it from your machine.
- **Do not revoke it with `POST /credentials/revoke`.** That revokes the whole GitHub CLI authorization, including
  your everyday token and the deploy keys created with it.
- Other processes on your machine use the elevated token while the command runs.
- After Ctrl-C, wait for the `restored the original token` line; your prompt may come back first.

A mode with a dedicated OAuth App that never touches your everyday token is tracked in
[#12](https://github.com/kenchan/gh-sudo/issues/12).

## License

[MIT](LICENSE)
