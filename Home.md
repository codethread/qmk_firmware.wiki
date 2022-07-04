Useful links

```sh
qmk compile

# assuming you can flash keyboard, currently ADJUST LAYER + `
sleep 5; qmk flash 
```

- [config options](https://docs.qmk.fm/#/config_options?id=behaviors-that-can-be-configured)
- [full list of keycodes](https://docs.qmk.fm/#/keycodes?id=modifiers)
- [cli commands](https://docs.qmk.fm/#/cli_commands)

setup
```sh
qmk config user.keyboard=preonic/rev3_drop
qmk config user.keymap=codethread
```

```sh
# get C lsp
qmk generate-compilation-database
```