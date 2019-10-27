`dynamic-wallpaper-importer` is a command-line tool that can be used to convert a .heic dynamic wallpaper to a dynamic wallpaper package suitable for this plugin.

The tool is very easy to use, you just need to point it to the source .heic file and specify the desired id as well the human-readable name, e.g.

```sh
dynamic-wallpaper-importer --source path/to/wallpaper.heic --id fancy_wallpaper --label "Fancy Wallpaper"
```

After running that command, you can install the imported wallpaper with the following command

```sh
kpackagetool5 --type Wallpaper/Dynamic --install fancy_wallpaper
```

## Links

* [dynamic-wallpaper-importer](https://github.com/zzag/dynamic-wallpaper-importer)