# Home assistant

## Todo list

- Push to Github
- Conf backup/git
- Connect Tydom to RPI via RJ45 and Tomato router
- Block Tydom DNS?
- Temperature humidity sensor 

## Deployment

1. Run everything below as a dedicated user, not as `rpi`, to keep permissions narrow.

```sh
sudo apt install systemd-container          # provides machinectl
sudo useradd --create-home --shell /usr/sbin/nologin homeassistant
sudo loginctl enable-linger homeassistant   # keep the user's systemd running without a login (start at boot)
sudo machinectl shell homeassistant@ /bin/bash  # open a shell as that user (a proper user session, needed for systemctl --user)
```

2. Create config folders

```sh
mkdir -p ~/.local/etc/acme.sh
mkdir -p ~/.local/etc/home-assistant
mkdir -p ~/.local/etc/mosquitto/config
```

3. Init the certificate manager

```sh
podman run --rm \
  -v ~/.local/etc/acme.sh:/acme.sh \
  ghcr.io/acmesh-official/acme.sh \
  --register-account --server letsencrypt -m MY_EMAIL
```

4. Insert Podman secrets

```sh
create_secret() {
  local name="$1" prompt="$2" val
  read -rsp "$prompt: " val </dev/tty; echo
  podman secret rm "$name" 2>/dev/null

  podman kube play - >/dev/null <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: $name
data:
  value: $(printf %s "$val" | base64 -w0)
EOF
}

create_secret home-assistant-tydom-mac                      "Tydom MAC"
create_secret home-assistant-tydom-password                 "Tydom password"
create_secret home-assistant-mosquitto-password             "Mosquitto password"
create_secret home-assistant-acme-sh-porkbun-api-key        "Porkbun API key"
create_secret home-assistant-acme-sh-porkbun-secret-api-key "Porkbun Secret API key"
create_secret home-assistant-acme-sh-register-email         "acme.sh Register Email"

podman secret ls
```

5. Install systemd service

`podman generate systemd` is deprecated, use a Quadlet instead:

```sh
mkdir -p ~/.config/containers/systemd
# the YAML lives next to the unit (relative Yaml= paths resolve against the unit's directory)
cp podman-kube.yml ~/.config/containers/systemd/home-assistant-pod.yml
cat > ~/.config/containers/systemd/home-assistant.kube <<EOF
[Unit]
Description=Home Assistant pod

[Kube]
Yaml=home-assistant-pod.yml

[Install]
WantedBy=default.target
EOF

podman kube down podman-kube.yml
systemctl --user daemon-reload
systemctl --user start home-assistant.service
```

## Manage

Podman start/stop commands

```sh
podman kube play --replace podman-kube.yml

podman kube down podman-kube.yml
```
