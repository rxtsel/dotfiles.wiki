# Welcome to the Dotfiles wiki!

### Gallery my tiling window manager...

Note: Todos los comandos acontinución son necesarios para mi setup, ¡ALGUNOS COMANDOS SÓLO FUNCIONAN UNA VEZ INICIADO EL GESTOR DE VENTANA!

# [Bspwm](https://github.com/rxtsel/Dotfiles/wiki/Bspwm)
![image](https://user-images.githubusercontent.com/85462420/158041264-df60aa28-7a8f-4941-a195-c557fd5188c1.png)
![image](https://user-images.githubusercontent.com/85462420/158042827-104c7504-dac5-4b68-a4d1-949a77409007.png)


# [Qtile](https://github.com/rxtsel/Dotfiles/wiki/Qtile) 
![2022-02-08_23-56](https://user-images.githubusercontent.com/85462420/153125236-79f03215-2184-42ed-8d91-68911152c500.png)
![2022-02-09_00-01](https://user-images.githubusercontent.com/85462420/153125257-473f70dc-0dde-4e0e-acfe-aa07270b8aa8.png)

# Requiriments
Instalar terminal:
```bash
pacman -S alacritty
```
cambia la distribución a español latino:

```bash
setxkbmap latam
```
Instala un menú como
**[rofi](https://wiki.archlinux.org/index.php/Rofi)**:

```bash
sudo pacman -S rofi
```
## Fondo de pantalla

Lo primero es lo primero, tu pantalla se ve negra y vacía, así que probablemente
quieras un fondo más bonito para no sentirte tan deprimido. Puedes abrir
*firefox* usando *rofi* y descargar un fondo de pantalla. Después instala
**[feh](https://wiki.archlinux.org/index.php/Feh)**
y pon tu fondo:

```bash
sudo pacman -S feh
feh --bg-scale ruta/al/fondo/de/pantalla
```

## Audio

En este punto, no hay audio, necesitamos
**[pulseaudio](https://wiki.archlinux.org/index.php/PulseAudio)**.
Recomiendo instalar un programa gráfico para manejar el audio como
**[pavucontrol](https://www.archlinux.org/packages/extra/x86_64/pavucontrol/)**,
porque todavía no tenemos atajos de teclado para ello.

```bash
sudo pacman -S pulseaudio pavucontrol
```
En Arch,
[pulseaudio está activado por defecto](https://wiki.archlinux.org/index.php/PulseAudio#Running),
pero puede que tengas que reiniciar para que *pulseaudio* arranque. Después de
reiniciar, abre *pavucontrol* usando *rofi*, activa el audio (porque está en
"mute") y debería estar todo correcto.

Instale **[pamixer](https://www.archlinux.org/packages/community/x86_64/pamixer/)** para controlar el volumen:
```bash
sudo pacman -S pamixer
```
Si estás en un portátil, probablemente también necesites controlar el brillo de tu pantalla,
para ello recomiendo
**[brightnessctl](https://www.archlinux.org/packages/community/x86_64/brightnessctl/)**:

```bash
sudo pacman -S brightnessctl
```

## Almacenamiento

Otra utilidad básica que podrías necesitar es montar de forma automática
unidades de almacenamiento externas. Para ello uso
**[udisks](https://wiki.archlinux.org/index.php/Udisks)**
y **[udiskie](https://www.archlinux.org/packages/community/any/udiskie/)**.
*udisks* es una dependencia de *udiskie*, así que solo instalaremos este
último. Instala también el paquete
**[ntfs-3g](https://wiki.archlinux.org/index.php/NTFS-3G)**
para leer y escribir en discos NTFS:

```bash
sudo pacman -S udiskie ntfs-3g
```

## Notificaciones

Me gusta tener notificaciones en el escritorio también, para ello tienes que
instalar
[**Dunst**](https://wiki.archlinux.org/title/Dunst),
[**libnotify**](https://wiki.archlinux.org/index.php/Desktop_notifications#Libnotify)
y [**notification-daemon**](https://www.archlinux.org/packages/community/x86_64/notification-daemon/):

```bash
sudo pacman -S libnotify notification-daemon
```

En nuestro caso,
[esto es lo que tenemos que hacer para tener notificaciones](https://wiki.archlinux.org/index.php/Desktop_notifications#Standalone):

```bash
# Crea este fichero con nano o vim
sudo nano /usr/share/dbus-1/services/org.freedesktop.Notifications.service
# Pega estas líneas
[D-BUS Service]
Name=org.freedesktop.Notifications
Exec=/usr/lib/notification-daemon-1.0/notification-daemon
```

Pruébalo:

```bash
notification-send "Hola Mundo"
```
## Xinit

Como he mencionado antes, estos cambios no son permanentes. Para que lo sean
necesitamos un par de cosas. Primero instala
**[xinit](https://wiki.archlinux.org/index.php/Xinit)**:

```bash
sudo pacman -S xorg-xinit
```

Ahora puedes usar *~/.xinit* para lanzar programas antes de que se ejecute
el gestor de ventanas:

```bash
touch ~/.xinit
```

Por ejemplo, si escribes esto en tu *~/.xinit*:

```bash
setxkbmap latam &
```

Cada vez que inicias sesión tendrás los iconos de la bandeja del sistema, tu
distribución de teclado y monitores configurados.

## AUR helper

Ahora que ya tienes un poco de software que te permite usar tu PC sin perder
la paciencia, es hora de hacer cosas más interesantes. Primero, instala un
**[AUR helper](https://wiki.archlinux.org/index.php/AUR_helpers)**, yo uso
**[yay](https://github.com/Jguer/yay)**:

```bash
sudo pacman -S base-devel git
cd /opt/
sudo git clone https://aur.archlinux.org/yay-git.git
sudo chown -R username:username yay-git/
cd yay-git
makepkg -si
```
## Explorador de archivos

Hasta ahora siempre hemos manejado los ficheros a través de la terminal, pero
puedes instalar un explorador de archivos. Para uno gráfico, recomiendo
**[thunar](https://wiki.archlinux.org/index.php/Thunar)**:

```bash
sudo pacman -S thunar
```

## Tema de GTK

El momento que has estado esperando ha llegado, finalmente vas a instalar un
tema oscuro. Yo uso *Orchis Dark o Colloid*, puedes descargar una versión
[aquí](https://www.gnome-look.org/p/1357889/), con sus respectivos iconos
[aquí](https://www.gnome-look.org/p/1400021).

```bash
# Asumiendo que has descargado Orchis Dark
cd Downloads/
sudo pacman -S unzip
unzip Orchis*
unzip Mkos*
rm -rf Orchis*
rm -rf Mkos*

# Haz tu tema visible a GTK
sudo mv Orchis* /usr/share/themes
sudo mv Mkos* /usr/share/icons
```

Hay herramientas gráficas para cambiar temas cómo **[lxappearance](https://www.archlinux.org/packages/community/x86_64/lxappearance/)**,
que es un programa independiente del entorno de escritorio para realizar esta
tarea, y te permie previsualizar los temas.

```bash
sudo pacman -S lxappearance
```

Finalmente, si quieres transparencia y demás instala un compositor:

```bash
cd Downloads
git clone https://aur.archlinux.org/packages/picom-jonaburg-git
cd picom
makepkg -si

# Pon esto en ~/.xinitrc
picom &
```

### Imágenes

Para ver imágenes, de los programas gráficos que he probado
[geeqie](https://www.archlinux.org/packages/extra/x86_64/geeqie/) es el mejor:

```bash
sudo pacman -S geeqie
```

### Vídeo y audio

Aquí sin duda el clásico
[vlc](https://wiki.archlinux.org/index.php/VLC_media_player_(Espa%C3%B1ol))
es lo que necesitamos:

```bash
sudo pacman -S vlc
```


