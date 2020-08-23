You can configure sidebar menu by specifying items in `config.toml`, following the next structure:

```toml
[menu]
    [[menu.main]]
        identifier = "home"
        name = "Homepage"
        url = "/"
        weight = -100
        pre = "home"
    [[menu.main]]
        identifier = "about"
        name = "About me"
        url = "/about"
        weight = -90
        pre = "user"
```

Stack uses `pre` field to specify the SVG icon for each menu item (might not be the best approach). It will look for SVG icons placed under `assets/icons` [folder](https://github.com/CaiJimmy/hugo-theme-stack/tree/master/assets/icons). 

By that way, theme will look for `home.svg` and `user.svg` placed under `assets/icons`, and extract their contents.

Icons are extracted from [Tabler Icons](https://tablericons.com/). You can download manually more icons from their website, and place them under `assets/icons`
folder of your Hugo website (to avoid being overwritten by theme update)