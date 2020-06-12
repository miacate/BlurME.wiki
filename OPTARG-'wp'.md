# `-c`
```
while sleep 1
do
echo "$wp_blur"
echo 'Bluring with scale of '"$blur"
if [ -z "$wp" ]; then
    echo "No wallpaper set"
    echo "Use '-c'"
    exit 1
else
    echo 'Wallpaper is '"$wp"
fi
```
Is the  first `OPTARG` check.
\
It checks if `-c` has been used to set the wallpaper!
\
In the case that `-c` has not been used, BlurME exits with `Exit Code 1`