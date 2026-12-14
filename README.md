# APT Repository

APT repository for Debian-based Linux distributions (`amd64` and `arm64`).

## Setup

Add the repository signing key and APT source:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://apt.jazali.net/archive-keyring.gpg | sudo tee /etc/apt/keyrings/jazali.gpg >/dev/null
sudo tee /etc/apt/sources.list.d/jazali.sources >/dev/null <<'EOF'
Types: deb
URIs: https://apt.jazali.net
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/jazali.gpg
EOF
sudo apt-get update
```

After that, you can install a package with:

<pre>
sudo apt-get install -y <b><i>package_name</i></b>
</pre>

## Signing Key Verification

The repository metadata is signed with GPG. You can verify the downloaded
keyring against the expected fingerprint:

```bash
gpg --show-keys --with-fingerprint /etc/apt/keyrings/jazali.gpg
```

## Removal

To remove the repository:

```bash
sudo rm -f /etc/apt/sources.list.d/jazali.sources /etc/apt/keyrings/jazali.gpg
sudo apt-get update
```

This repository is published automatically by GitHub Actions.
