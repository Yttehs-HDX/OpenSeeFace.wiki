# Usage

## Install `uv`

### ArchLinux

```bash
sudo pacman -S uv
```

### Gerneral

```bash
pipx install uv
```

## Install Dependencies

Clone the repo first.

```bash
make setup
```

## Configure Vtuber Studio

Refer to

```bash
$ make show_config
Please run maually:
  echo "ip=0.0.0.0\nport=11573" >> "/path/tp/Vtube\ Studio_Data/StreamingAssets/ip.txt"
```

## Run

```bash
make run
```