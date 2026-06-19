For illustration purposes, we will use the `9.0.1` release of Valkey.

The same workflow applies for `valkey-ldap` (Launchpad repo: https://git.launchpad.net/valkey-ldap)

## Launchpad Release Workflow

To release a new version of Valkey to [Launchpad](https://git.launchpad.net/valkey/), follow these steps:
1. Clone Valkey from GitHub: `git clone https://github.com/valkey-io/valkey`
2. Checkout the release tag: `git checkout 9.0.1`
3. Create a new branch with the same name as the Launchpad main branch: `git checkout -b lp-9`
4. Change remote origin to Launchpad: `git remote set-url origin git+ssh://<your-username>@git.launchpad.net/valkey`
5. Push the branch to Launchpad: `git push origin lp-9`
6. Create a new tag with the same name as the release tag: `git tag -a lp-9.0.1 -m "Release 9.0.1"`
7. Push the tag to Launchpad: `git push origin lp-9.0.1`

The release is now available on Launchpad.

## Snap Release Workflow

To update the snap package, follow these steps:
1. Clone the snap package from GitHub: `git clone https://github.com/canonical/charmed-valkey-snap.git`
2. Create a new branch for the release: `git checkout -b 9.0.1`
3. Update the `version` and `parts.etcd.source-tag` in the `snapcraft.yaml` file to `9.0.1`
4. Commit the changes: `git commit -m "Release 9.0.1"`
5. Push the branch to GitHub: `git push origin 9.0.1`
6. Create a pull request to branch `9-26.04` and merge it.
