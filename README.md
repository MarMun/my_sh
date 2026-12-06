# my_sh
.zsh &amp; .bashrc &amp; terminal related configs

## Install

### Git clone

```bash
cd ~
git clone git@github.com:MarMun/my_sh.git .my_sh
```

### Copy / adjust RC-Examples

```bash
cp .bashrc.example .bashrc
cp .zshrc.example .zshrc
cp .tmux.conf.example .tmux.conf
```

### Embed in local configs

```bash
cd .my_sh
./install.sh
```

## VPS SSH keys and resilient tunnels

Set `VPS_USER`, `VPS_HOST`, and optionally `VPS_IDENTITY` in your local shell
config. The default key is `~/.ssh/id_ed25519_vps`.

Run the setup once and enter the VPS password when prompted:

```bash
vps_ssh_setup
```

This creates a dedicated Ed25519 key if needed, installs its public key on the
VPS, and verifies passwordless authentication. If `VPS_IDENTITY` already points
to a key, that key is reused. A newly generated key has no passphrase so the
tunnel can reconnect unattended; keep the private file protected and never
commit it.

Start the tunnel with:

```bash
vps_tunnel
```

The tunnel uses key-only, non-interactive authentication and retries every five
seconds after a disconnect. SSH keepalives detect stale connections after sleep
or network changes, then establish a new connection automatically. Closing the
MacBook lid can still suspend all processes; the tunnel reconnects after wake.
Use **Ctrl+C** in the tunnel terminal to stop it.
