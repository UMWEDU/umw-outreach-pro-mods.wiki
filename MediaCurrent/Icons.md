The umw-custom-blocks plugin supports the [Iconoir](https://iconoir.com/) icon set. At the time of this writing, it supports it in two separate ways, which causes a slight difference between using the Icon block type and using header/footer menus that support icons.

The Icon block type has a field for the Icon Slug. This supports only Iconoir icons, and here you should type in the exact slug found on the [Iconoir home page](https://iconoir.com/).

Menus support all of Iconoir, plus any other icon found in the root of the `public/assets/icons` folder in the plugin. (Currently the only extra icons there are social network logos for the footer.) Menu icon classes all start with `icon-`. To use an Iconoir icon, then add `iconoir-`, followed by the Iconoir slug.

Put more clearly:

1.  To use the Iconoir `shield` icon in the Icon block, type `shield`. To use it on a menu item, type `icon-iconoir-shield`.
    
2.  If you type `facebook` into an Icon block, you’ll get Iconoir’s version. If you type `icon-facebook` as a menu item class, you'll get the custom version for the footer. If you want Iconoir's version on a menu item, type `icon-iconoir-facebook`.
    

In the future, we plan to make the Icon block show a picker where you choose icons visually, so you’ll never have to type anything there manually. There are no plans to change how menu item icons work.