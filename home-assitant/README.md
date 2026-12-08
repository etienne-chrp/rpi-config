
- Push to Github
- Conf backup/git
- Connect Tydom to RPI via RJ45 and Tomato router
- Block Tydom DNS?
- Temperature humidity sensor
- Lock versions
- 


```sh
mkdir -p ~/.local/etc/acme.sh
mkdir -p ~/.local/etc/home-assistant
mkdir -p ~/.local/etc/mosquitto/config
```

```sh
podman run --rm \
  -v ~/.local/etc/acme.sh:/acme.sh \
  ghcr.io/acmesh-official/acme.sh \
  --register-account --server letsencrypt -m MY_EMAIL
```

```sh
podman kube play --replace podman-kube.yaml

podman kube down podman-kube.yaml
```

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

```sh
podman generate systemd --files --name  home-assistant-pod
```