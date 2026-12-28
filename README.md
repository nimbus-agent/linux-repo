# Nimbus packages for apt and dnf

The apt and yum repositories of [Nimbus](https://github.com/nimbus-agent/Nimbus), served from
`https://nimbus-agent.github.io/linux-repo`. Stable releases only, for x86-64. The repository
metadata is signed with the Nimbus release key.

| Package | What it installs |
| --- | --- |
| `nimbus-headless` | The gateway and the `nimbus` command |
| `nimbus` | The desktop app, which includes both (experimental) |

**To install, follow
[Linux repositories (apt / yum)](https://github.com/nimbus-agent/Nimbus/blob/main/docs/install.md#linux-repositories-apt--yum)
in the install guide.** It gives the commands and the fingerprint of the key. Compare the fingerprint
before you trust the key.

## What is in this repository

This branch is not what you install from. Each stable Nimbus release builds and signs the whole site,
attaches it here as `site.tar` to a prerelease named `site-<version>-…`, and `deploy-site.yml` puts it on
GitHub Pages. The newest three of these prereleases are kept. The `apt/` and `yum/` folders on `main`
are older: they are what this branch held before the site moved to releases, and they no longer change.

To see which versions are served now:

```sh
curl -fsSL https://nimbus-agent.github.io/linux-repo/apt/dists/stable/main/binary-amd64/Packages \
  | grep -E '^(Package|Version)'
```

Nothing here is edited by hand. How it works, and how to serve an earlier site again:
[linux-repo deploy](https://github.com/nimbus-agent/Nimbus/blob/main/docs/ci-secrets.md#linux-repo-deploy).
Report a problem with a package in the [Nimbus repository](https://github.com/nimbus-agent/Nimbus/issues).
