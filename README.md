# Raspberry Pi config

## Copy config to your Raspberry Pi

```bash
RPI_USER=rpi
RPI_HOST=192.168.2.52

for f in $(find ./config -type f); do
  scp "$f" "$RPI_USER@$RPI_HOST:${f#./config}"
done
```

## Backup config from your Raspberry Pi

```bash
RPI_USER=rpi
RPI_HOST=192.168.2.52

for f in $(find ./config -type f); do
  scp "$RPI_USER@$RPI_HOST:${f#./config}" "$f"
done
```

## Install dependencies

```
sudo apt install -y \
  raspotify \
  bluetooth \
  bluez-tools
```
