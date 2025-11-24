This guide aims to help you create your custom moon texture, test it in game, and also: publish to PDX Mods to share your creations.

## Before Started
Make sure that BetterMoonLight Mod (over 2.0.0 version) and its dependencies has been installed and activated in game. It implements all functions to override moon texture and capabilities for customization

## Folder Structure
In one texture pack, you can add any numbers of moon texture presets into your mod pack, all presets should be declared in `betterMoonLight.moonTextures.json` file, and all texture image files should also put in same folder.
The texture pack folder structure should look like below:
```
DesertMapThemeTexturePack/
├── YourTexturePackName/                     # Folder that will be uploaded to PDXMods (any name)
|   ├── betterMoonLight.moonTextures.json    # config file (necessary)
|   |  # One of your moon texture albedo image file (you can give it any name! but file format should be .png)
│   ├── OneOfYourTextureAlbedo.png          
│   ├── OneOfYourTextureNormal.png           # normal map (It is Optional)
│   ├── OneOfAnotherTextureAlbedo.png
|   └── ....png
|
├── Properties/                              # Folder with listing Configuration Files
│   ├── PublishConfiguration.xml             # PDXmods Mod Listing Properties
│   ├── icon.png                             # image with 1:1 ratio (at least 600x600px)
│   ├── gallery1.jpg                         # image with 16:9 ratio (less than 2mb)
│   ├── gallery2.jpg                         # image with 16:9 ratio
│   └── gallery....jpg                       # image with 16:9 ratio
│
├── lang/                                    # folder for `I180 Everywhere` mod
│   ├── en-US.json                           # localization for your texture selections text (in English)
│   └── ....json                             # any other language localization configs
```

## betterMoonLight.moonTextures.json
The file that declares all your custom moon texture, as a JSON file format, should be written like below:
```jsonc
{
    "scope": "YourTexturePackName",                     // Your scope name, could be any name
    "assets": [
        {
            "name": "YourSelectionName",                // could be any name
            "albedo": "OneOfYourTextureAlbedo.png",     // the moon albedo texture file name (in same folder)
            "normal": "OneOfYourTextureNormal.png",     // the moon normal texture file name (in same folder, optional)
            "sphericalRender": true                     // use spherical illumination, optional (and default is true)
        },
        {
            "name": "YourSelectionName2",               // could be any name
            "albedo": "OneOfAnotherTextureAlbedo.png",  // the moon albedo texture file name (in same folder)
            "sphericalRender": false                    // if setting to false, the moon will be treat as self-illuminating celestial body
        },
        {
            "name": "YourSelectionName3",               // could be any name
            "albedo": "OneOfAnotherTextureAlbedo.png",  // the moon albedo texture file name (in same folder)
        },
        /* ... */
    ]
}
```

## Testing
`BetterMoonLight` Mod also scans `<LocalMods>` folder to search for local moon texture pack
(in Windows system, it should be at `C:\Users\<your user>\AppData\LocalLow\Colossal Order\Cities Skylines II\Mods`). 
So you can copy your texture pack to test your texture in game (and keep the folder structure above, except `Properties` folder)

If you update your texture or configs when game is running, you can find an reload button in Developer's Panel > `BetterMoonLight` tab, new textures & selections should be loaded after pressing it.
(The `BetterMoonLight` tab will shown only if `Show Options in Developer Panel` checked in Mod Setting Options)

## Localizations
All moon texture selections shown in BetterMoonLight in front-end settings can be translated 
by providing localization configs files to `I180 Everywhere` mod in `\lang` folder.
For each of your selections delcared in `betterMoonLight.moonTextures.json`, the localized text key should be: 
`BetterMoonLight.Texture[<SCOPE_NAME>.<ASSET_NAME>]`

#### Explanation of `<SCOPE_NAME>` and `<ASSET_NAME>`
The `<SCOPE_NAME>` is the value of "scope" key defined in `betterMoonLight.moonTextures.json`,
and the `<ASSET_NAME>` is the value of "name" key from any moon texture asset definition.

As following example, you have defined the scope as "YourTexturePackName" and one asset name as "YourSelectionName",
the localized text key should be "BetterMoonLight.Texture[YourTexturePackName.YourSelectionName]"
```jsonc
{
    "scope": "YourTexturePackName",
    "assets": [
        /* ... */
        {
             "name": "YourSelectionName",
             "albedo": "..."
             /* ... */
        }
    ]
}
```
Then in any language config file (eg. lang\en-US.json for English localization text ), add entry below to translate your texture selection:
```jsonc
{
    /* ... */
    "BetterMoonLight.Texture[YourTexturePackName.YourSelectionName]": "Your Selection been translated"
    /* ... */
}
```

### What if localization missing?
`BetterMoonLight` mod will choose to display `<SCOPE_NAME>.<ASSET_NAME>` in front-end UI. 
Still use above example, the selection will be display as "YourTexturePackName.YourSelectionName" if its localized text key is missing.

## Example Mod

https://github.com/Cmyna/BetterMoonLight.EarthTexturePack

## TODO