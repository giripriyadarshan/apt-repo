# Grafr APT Repository

Signed APT repository for [Grafr](https://github.com/giripriyadarshan/grafr) (`amd64` and `arm64` `.deb` packages for Debian/Ubuntu).

**GPG Signing Key Fingerprint:** `C0CD62BDFA1D478E12A9AE41EFC45376F3331ABD`

## Installation

```sh
sudo mkdir -p /usr/share/keyrings
curl -fsSL https://giripriyadarshan.github.io/apt-repo/public.gpg | sudo gpg --dearmor -o /usr/share/keyrings/grafr-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/grafr-archive-keyring.gpg] https://giripriyadarshan.github.io/apt-repo stable main" | sudo tee /etc/apt/sources.list.d/grafr.list
sudo apt-get update
sudo apt-get install -y grafr
```
