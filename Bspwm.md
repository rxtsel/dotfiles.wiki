# Installing BSPWM
Primero nos logeamos, una vez logueados, ejecutamos los siguientes comandos:

```bash
sudo pacman -S xorg xorg-server xorg-xinit alacritty
```

```bash
sudo pacman -S bspwm sxhkd
```
Instalar una terminal:
```bash
sudo pacman -S alacritty
```
Nos ubicamos en la carpeta raíz:
```bash
pwd
#Nos tendría que imprimir /home/más_el_nombre _de _tu _usuario; en mi caso rxtsel:
/home/rxtsel
#Si NO nos imprime esa ruta, entonces escribimos:
cd /home/rxtsel/
```
una vez en /home/rxtsel, escribimos:
```bash
cp /etc/X11/xinit/xinitrc ~/.xinitrc
nvim .xinitrc
```
Dentro del archivo .xinitrc pondremos esto:
```bash
setxkbmap latam &
bspwm
```
ahora configuramos bspwm y mapeamos los atajos de teclado:
```bash
cd .config
mkdir bspwm
mkdir sxhkd
```
Abrimos la carpeta bspwm:
```bash
cd bspwm
#copiamos el archivo por default:
cp /usr/share/doc/bspwm/examples/bspwmrc ~/.config/bspwm/
```

Ahora Mapeamos las teclas: 
```bash
cd ~/.config/sxhkd/
#Una vez ubicados en sxhkd copiamos las teclas por default
cp /usr/share/doc/bspwm/examples/sxhkdrc ~/.config/sxhkd/
```
y listo. Apartir de aquí ya lo podremos personalizar a nuestro gusto.

Vamos a reiniciar e iniciar bspwm:
```bash
reboot
```
Una vez reiniciado, nos logueamos, luego ejecutamos el siguiente comando:
```bash
startx
```
Listo estamos dentro de bspwm.

# Configuración básica de Bspwm

Ahora que estás dentro de bspwm, deberías conocer algunos de los atajos de
teclado que vienen por defecto. Luego podrás cambiarlos sin problema.

| Atajo                | Acción                              |
| -------------------- | ----------------------------------- |
| **mod + enter**      | abrir terminal                         |
| **mod + k**          | ventana siguiente                   |
| **mod + j**          | ventana anterior                    |
| **mod + w**          | cerrar ventana                      |
| **mod + [12345678]** | ir al espacio de trabajo [12345678] |
| **mod + alt + r**   | reiniciar bspwm                     |
| **mod + alt + q**   | cerrar sesión                       |

Antes de hacer nada, si no tienes la distribución del teclado en inglés,
deberías cambiarla usando *setxkbmap*. Abre una *terminal* con **mod + enter**, y
cambia la distribución a español latino:
```bash
setxkbmap latam
```

Ten en cuenta que este cambio no es permanente, si reinicias el PC tendrás que
esribir el comando anterior de nuevo. Para que el cambio sea parmanente abre una consola con **mod + enter** y escribe el siguiente comando:
```bash
nvim .xinitrc
```
- Inserta una nueva linea antes de la linea bspwm y escribe: **setxkbmap latam** y guarda los cambios. Ya deberías tener permanentemente el teclado en latino.

Véase mis configuraciones de bspwmrc [aquí](https://github.com/rxtsel/Dotfiles/blob/main/.config/bspwm/bspwmrc) y mis mapeos [aquí](https://github.com/rxtsel/Dotfiles/blob/main/.config/sxhkd/sxhkdrc).

# Requirements
En mis configs de bspwm y sxhkd tengo mapeado las teclas para controlar el brillo y el volumen, si no quieres ningun error primero instala esto:
```bash
sudo pacman -S pulseaudio pavucontrol pamixer brightnessctl
```
# Software que utilizo


| Software                                                                                            | Utilidad                                      |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| **[networkmanager](https://wiki.archlinux.org/index.php/NetworkManager)**                           | Autoexplicativo                               |
| **[network-manager-applet](https://wiki.archlinux.org/index.php/NetworkManager#nm-applet)**         | *NetworkManager* systray                      |
| **[pulseaudio](https://wiki.archlinux.org/index.php/PulseAudio)**                                   | Autoexplicativo                               |
| **[pavucontrol](https://www.archlinux.org/packages/extra/x86_64/pavucontrol/)**                     | *pulseaudio* GUI                              |
| **[pamixer](https://www.archlinux.org/packages/community/x86_64/pamixer/)**                         | *pulseaudio* CLI                              |
| **[brightnessctl](https://www.archlinux.org/packages/community/x86_64/brightnessctl/)**             | Brillo para portátiles                        |
| **[Dunst](https://wiki.archlinux.org/title/Dunst)**                                                 | Demonio de notificaciones                     |
| **[libnotify](https://wiki.archlinux.org/index.php/Desktop_notifications)**                         | Notificaciones de escritorio                  |
| **[notification-daemon](https://www.archlinux.org/packages/community/x86_64/notification-daemon/)** | Autoexplicativo                               |
| **[ntfs-3g](https://wiki.archlinux.org/index.php/NTFS-3G)**                                         | Leer y escribir NTFS                          |
| **[glib2](https://www.archlinux.org/packages/core/x86_64/glib2/)**                                  | Basura                                        |
| **[gvfs](https://www.archlinux.org/packages/extra/x86_64/gvfs/)**                                   | Basura para GUIs                         |

## Fuentes, temas y GTK

| Software                                                                               | Utilidad                               |
| -------------------------------------------------------------------------------------- | -------------------------------------- |
| **[Picom](https://github.com/jonaburg/picom)**                                         | Compositor para Xorg                   |
| **[Mononoki Nerd fonts](https://www.nerdfonts.com/font-downloads)**                    | Nerd Font para iconos                  |
| **[JetBrains Mono](https://www.jetbrains.com/es-es/lp/mono/)**                         | Fuente Para Qtile                      |
| **[Tela circle](https://www.gnome-look.org/p/1359276/)**                               | Iconos                                 |
| **[Dracula Cursor](https://www.pling.com/s/Gnome/p/1669262)**                          | Cursor                                 |
| **[Orchis](https://www.pling.com/s/Gnome/p/1357889)**                                  | Tema Gtk                               |
| **[Colloid](#)**                                                                       | Tema Gtk                               |
| **[Mkos-big-sur](#)**                                                                  | Iconos                                 |
| **[lxappearance](https://www.archlinux.org/packages/community/x86_64/lxappearance/)**  | GUI para cambiar temas                 |
| **[feh](https://wiki.archlinux.org/index.php/Feh)**                                    | CLI para establecer fondos de pantalla |

## Apps

| Software                                                              | Utilidad                           |
| --------------------------------------------------------------------- | ---------------------------------- |
| **[alacritty](https://wiki.archlinux.org/index.php/Alacritty)**       | Emulador de Terminal               |
| **[thunar](https://wiki.archlinux.org/index.php/Thunar)**             | Gestor de archivos gráfico         |
| **[neovim](https://wiki.archlinux.org/index.php/Neovim)**             | Editor de texto basado en terminal |
| **[rofi](https://wiki.archlinux.org/index.php/Rofi)**                 | Menú y navegación                  |
| **[redshift](https://wiki.archlinux.org/index.php/Redshift)**         | Cuida tus ojos                     |
| **[Thunderbird](https://wiki.archlinux.org/title/Thunderbird#Installation)**   | Para enviar y recibir correos      |
