```
wp_blur="$PWD///output.png"
wp=""
output=""
while getopts ":w:b:c:o:" opt
do
  case "$opt" in
    w ) wid=$OPTARG;;
    b ) blur=$OPTARG;;
    c ) wp=$OPTARG;;
    o ) output=$OPTARG;;
  esac
done
KDEB () {
    dbus-send --session --dest=org.kde.plasmashell --type=method_call /PlasmaShell org.kde.PlasmaShell.evaluateScript 'string:var Desktops = desktops();for (i=0;i<Desktops.length;i++) {d = Desktops[i];d.wallpaperPlugin = "org.kfunde.image";d.currentConfigGroup = Array("Wallpaper","org.kde.image","General");d.writeConfig("Image", "file:///'$wp_blur'");}'
}
KDEW () {
    dbus-send --session --dest=org.kde.plasmashell --type=method_call /PlasmaShell org.kde.PlasmaShell.evaluateScript 'string:var Desktops = desktops();for (i=0;i<Desktops.length;i++) {d = Desktops[i];d.wallpaperPlugin = "org.kde.image";d.currentConfigGroup = Array("Wallpaper","org.kde.image","General");d.writeConfig("Image", "file://'$wp'");}'
}

trap 'echo "SIGINT caught!"; KDEW; exit 1' INT TERM
```
This is the full Initial setup of BlurME.
\
These commands setup the working space for BlurME! 
\
Without them, BlurME would need to be completely re-written!

# `getopts`
```
while getopts ":w:b:c:o:" opt
do
  case "$opt" in
    w ) wid=$OPTARG;;
    b ) blur=$OPTARG;;
    c ) wp=$OPTARG;;
    o ) output=$OPTARG;;
  esac
done
```
getopts is used here to setup BlurME to use Flags! 
\
This allows for custom amounts of Blur, easy Wallpaper setting, Window max's, and `output.png`!

# `KDEW`/`KDEB`
```
KDEB () {
    dbus-send --session --dest=org.kde.plasmashell --type=method_call /PlasmaShell org.kde.PlasmaShell.evaluateScript 'string:var Desktops = desktops();for (i=0;i<Desktops.length;i++) {d = Desktops[i];d.wallpaperPlugin = "org.kde.image";d.currentConfigGroup = Array("Wallpaper","org.kde.image","General");d.writeConfig("Image", "file:///'$wp_blur'");}'
}
```
and
```
KDEW () {
    dbus-send --session --dest=org.kde.plasmashell --type=method_call /PlasmaShell org.kde.PlasmaShell.evaluateScript 'string:var Desktops = desktops();for (i=0;i<Desktops.length;i++) {d = Desktops[i];d.wallpaperPlugin = "org.kde.image";d.currentConfigGroup = Array("Wallpaper","org.kde.image","General");d.writeConfig("Image", "file:///'$wp'");}'
}
```
are simple functions.
\
The main reason for switching to functions, is for Documenting how BlurME works!
\
Additionally, it allows the [trap](https://github.com/ThatGeekyWeeb/BlurME/wiki/Init#trap) to be formatted in a simple way. 

# `trap`
`trap 'echo "SIGINT caught!"; KDEW; exit 1' INT TERM`
This command *traps* `SIGINT` and `SIGTERM`!
> In *Posix sh*, `SIGINT` = `INT` and `SIGTERM` = `TERM`


This trap allows the wallpaper to be quickly reset when `ctrl` `+` `c` is pressed,
\
or when `kill -l` or `pkill` is run!.