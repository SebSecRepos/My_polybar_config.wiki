Buenas, comparto una forma de tener imágenes de fondo dinámicas con bspwm y feh, espero les funcione, utiliza systemd, hasta ahora me funciona muy bien


> No ejecutar como *root*

## Creamos el script 

```bash
sudo mkdir /opt/switch_background/
sudo touch /opt/switch_background/switch_background.sh

sudo chmod +x /opt/switch_background/switch_background.sh

```


## Contenido de switch_background.sh
```bash
#!/bin/bash

files=(/ruta/a/imagenes/*)

[ "${files[0]}" = "/ruta/a/imagenes/*" ] && exit 0

index=$((RANDOM % ${#files[@]}))
feh --bg-fill "${files[$index]}"

```



## Creamos el enlace simbólico
```bash
ln -s /opt/switch_background/switch_background.sh /usr/bin/switch_background
```


## Creamos archivos de
```bash
mkdir -p ~/.config/systemd/$(whoami)/
touch  ~/.config/systemd/$(whoami)/background.image.service
touch  ~/.config/systemd/$(whoami)/background.image.timer
```

## background.image.service
```bash
[Unit]
Description=Update background

[Service]
Type=oneshot
ExecStart=/usr/bin/switch_background
[Unit]
Description=Change background every 15 seconds
```

## background.image.timer
```bash
[Unit]
Description=Change background every 15 seconds

[Timer]
OnBootSec=15s
OnUnitActiveSec=15s
AccuracySec=1s

[Install]
WantedBy=default.target
```



## Reestablecer systemd
```bash
systemctl --user daemon-reload             
systemctl --user disable background.image.timer
systemctl --user enable background.image.timer
systemctl --user start background.image.timer

systemctl --user start background.image.service

```