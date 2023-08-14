
```bash
	setxkbmap -layout us -variant intl
```


> Esta distribución de teclado inglés permite escribir caracteres como la ñ, por ejemplo al apretar [altgr] + [n] = ñ y para tildes [altgr] + [letra], por ejemplo 
> [altgr] + [o] = ó, el único problema es que no podemos hacer doble comilla, para ello seguir los siguientes pasos 


# Añadir las doble comillas configurando xmodmap 

Con xev, podemos ver los keycodes de las teclas y la funcion que desencadenan al presionarlas
```bash
	xev | grep keycode
```


>Para configurar las doble comillas usamos xmodmap, para ello creamos un archivo en la raíz del usuario llamado .Xmodmap
>El keycode de la tecla que debe generar comillas simples y con shift comillas dobles es ["48"] que suele tener como dibujo la [comilla simple y la doble] y se encuentra a la izquierda del [enter] , con la siguiente configuración podemos asignarle dicha función

```nano
	keycode 48 = apostrophe quotedbl
```

Aplicar configuración
```bash
	xmodmap .Xmodmap
```

-------


> En los archivos [ /etc/zsh/zshrc]  o [/etc/bash.bashrc] podemos dejar la configuración establecida de forma global

```bash
	setxkbmap -layout us -variant intl
	xmodmap /home/user/.Xmodmap
```

