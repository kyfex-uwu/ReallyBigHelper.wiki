## Specifications

To have your map use a custom chapter page, start by creating a file `mapname.reallybig.meta.yaml` in the same directory as your map called `mapname`. This file will be a yaml file, containing a structure with a bunch of things I'll call "nodes" (It makes things easier to explain later.) These nodes represent the tabs on the checkpoint select screen, and they can have the following properties:

- `id: number` EX: `id: 1` or `id: 4`  
The `id` property tells Celeste which checkpoint to load into when it's selected, starting with the starting checkpoint being `id: 0`. Do not include this if it has `Chapters` (see below)
- `text: string` EX: `text: checkpointName` or `text: myStringIdentifier`  
The `text` property serves as the translation key in a couple places. Keep this in mind when you see `text` mentioned down below. If you want this node to have a proper translation (instead of {ReallyBigHelper_something_something}) or a checkpoint preview photo, you want this.
- `icon: string` EX: `icon: startpoint` or `icon: YourName/YourMod/YourMap/customIcon`  
The `icon` property specifies the specific icon to show on this node's tab, and there's a list of built-in ones you can use at the bottom of this page. If you want to add your own icon, place a file in `Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons`.
- `tab: string` EX: `tab: chevron` or `icon: YourName/YourMod/YourMap/customTab`  
The `tab` property specifies the specific texture to show for this node's tab. There's a list of built in ones you can use: "chevron", "diamond", "flat", and "round". If you want to add your own icon, place a file in `Graphics/Atlases/Gui/areaselect/ReallyBigHelper/tabs`.
- `iconColor: hex color` EX: `iconColor: ff0000` or `iconColor: 5AE6A4`  
The `iconColor` property specifies the color of this node's icon. Make sure your value is a color in hex code, without a leading "#" or "0x" or anything else. If you're using a custom tab that is already colored, you probably want to set this to `ffffff` to make sure it isn't tinted.
- `tabColor: hex color` EX: `tabColor: ff8888` or `tabColor: BDF2D9`  
The `iconColor` property specifies the color of this node's tab. Make sure your value is a color in hex code, without a leading "#" or "0x" or anything else. If you're using a custom icon that is already colored, you probably want to set this to `ffffff` to make sure it isn't tinted. (Unless you're Frankie, in which case the `iconColor` and `tabColor` are swapped.)
- `displayType: option` EX: `displayType: info` or `displayType: preview`  
The `displayType` property tells Celeste what to render when this node's tab is selected. There are 3 options: "info", "preview", and "none". If "info" is given, Celeste will show the berries collected in that chapter (or group of chapters if Chapters is specified on this node) and the heart icon, if the heart was collected. If "preview" is given, Celeste will show a checkpoint preview photo. This photo should be located at `Graphics/Atlases/Checkpoints/YourName/YourMod/YourMapName/{text}.png`, where `{text}` should be the `text` property of this node. If "none" is selected, nothing will be shown.
- `flags: string list` EX: `flags: flag1,flag2` or `flags: someFlag,anotherFlag,evenMoreFlags`  
The `flags` property is a comma-separated list of flags to set when entering the level from this entry. Be careful *not* to include spaces between these flag names, unless you want spaces in your flags! (you most likely don't)
- `SpecialBerries: berry data list`  
The `SpecialBerries` property puts gold/silver/platinum/moonberries in the correct checkpoint, and makes sure they're counted in the correct checkpoint's strawberry count. Each entry in `SpecialBerries` should contain the chapter the berry is collected in (not the chapter it's picked up in!) and the type of berry it is: `gold`, `silver, `platinum`, or `moon`.  
EX:  
```yaml
SpecialBerries:
  - CollectedCheckpoint: 0
    Type: gold
  - CollectedCheckpoint: 0
    Type: platinum
  - CollectedCheckpoint: 4
    Type: silver
```
- `Mountain: mountain data`  
The `Mountain` property should be a `Mountain` object just like in a map's yaml file. [You can see the reference for that here.](https://github.com/EverestAPI/Resources/wiki/Overworld-Customisation) Note that the `Idle` property will not be used, and instead when the node's tab is selected, the Mountain's Select position will be used.
- `Chapters: chapter data list`  
The `Chapters` property should be a list of nodes. If the `Chapters` property is specified and has more than 1 child, selecting this node's tab will, instead of taking the player into the level, change the menu to show all of the specified child nodes. It will act like a folder of tabs. If you have `Chapters` specified, you should not have an `id` property.
- `Themes: theme specifications`
See [below](.#Themes) for what themes are and how to describe them.
- `EndScreens: endscreens`
The `EndScreens` property should be some named entries, each describing an end screen described [here.](https://github.com/EverestAPI/Resources/wiki/Chapter-Complete-Screen)

All of the properties are optional, except `id` and `Chapters`. (you need one or the other)

## The actual file
To write a `reallybig.meta` file, the root object should be a node. This node will not represent a chapter tab however, so you don't need properties like `text` or `icon`. Instead, the only properties that matter will be `Chapters` and `Mountain` (if you want it). Every node inside this root node's `Chapters` will be the tabs you see when you select "CLIMB" on your level.

Example file:
```yaml
Mountain:
    Select:
        Position: [ -1.390, 0.784, 7.593 ]
        Target: [ -0.052, 0.545, 6.125 ]
    Zoom:
        Position: [ -1.104, 0.661, 7.292 ]
        Target: [ -0.324, 0.565, 5.452 ]
    Cursor: [ -0.880595, 0.8781773, 6.77277 ]
    State: 0
Chapters:
  - id: 1
    text: flashback
    displayType: info
    flags: startingFromFlashback,secretObtainable
  - id: 0
    text: startingChapter
    icon: berry
    flags: startingFromBeginning
    displayType: preview
  - text: checkpointGroup
    tab: diamond
    displayType: preview
    Chapters:
      - id: 2
        text: lastChapter
        icon: circle
      - id: 3
        text: epilogue
        icon: heart
        Mountain:
            Select:
                Position: [ -14.479, 10.349, 19.110 ]
                Target: [ -12.877, 10.058, 17.949 ]
            Zoom:
                Position: [ -7.022, 8.125, 18.850 ]
                Target: [ -6.295, 7.898, 17.000 ]
            Cursor: [ 0.001, 0, 0 ]
            State: 0
            Rotate: true
            BackgroundMusicParams:
                moon: 1
```
Example dialog file:
```
ReallyBigHelper_MyName_MyMod_MyMap_startingChapter = START
ReallyBigHelper_MyName_MyMod_MyMap_flashback = Flashback
ReallyBigHelper_MyName_MyMod_MyMap_checkpointGroup = Present Day
ReallyBigHelper_MyName_MyMod_MyMap_lastChapter = Confrontation
ReallyBigHelper_MyName_MyMod_MyMap_epilogue = Epilogue
```
For this example map, there would also be preview images "startingChapter.png" and "checkpointGroup.png" inside `Graphics/Atlases/Checkpoints/MyName/MyMod/MyMap`.

## Themes
Themes can make styling your chapter tabs easy, if you're using the same type of tab frequently. Themes can make it so if you specify a certain `icon` for your tab, a corresponding `iconColor`, `tabColor`, and `tab` shape can be filled in automatically.

To define a theme, simply add a `Themes` property and populate it as follows. For every icon that you want to have a specific styling, add it as a property name. Then, under that property, add any `iconColor`, `tabColor`, and `tab` you'd like.

Example:
```yaml
Themes:
    checkpoint:
        tabColor: 00ffff
        tab: round
    checkpoints:
        iconColor: 000033
        tabColor: 444477
```
Note that in the previous example, any tabs with the `checkpoint` icon will have their icon color set to a lighter version of the `tabColor` specified in the theme, unless a `tabColor` is specified in the tab's data directly.

## End Screens
When working with end screens, your `EndScreens` property should look as follows (see https://github.com/EverestAPI/Resources/wiki/Chapter-Complete-Screen for all the ways to customize an end screen)
```yaml
EndScreens:
    customScreen:
        CompleteScreen:
            Atlas: "Endscreens/yourname/campaignname"
            MusicBySide:
              - event:/music/menu/complete_area # A-side
              - event:/music/menu/complete_bside # B-side
              - event:/music/menu/complete_bside # C-side
            Title:
                ASide: "AREACOMPLETE_NORMAL" # A-side complete ("Chapter Complete")
                BSide: "AREACOMPLETE_BSIDE" # B-side complete ("B-Side Complete")
                CSide: "AREACOMPLETE_CSIDE" # C-side complete ("C-Side Complete")
                FullClear: "AREACOMPLETE_NORMAL_FULLCLEAR" # A-side full clear ("Chapter Clear")
            Layers:
              - Type: "layer"
                Images: [ "00" ]
              - Type: "layer"
                Images: [ "01" ]
                Speed: [ 100.0, 0.0 ]
                Alpha: 0.8
              - Type: "ui" # don't forget to add this line for your text to appear
            ...
```

## Additional notes
- Checkpoint title translations will have the form `ReallyBigHelper_YourName_YourMod_YourMap_{text} = something` where `{text}` is your node's `text` property.
- If `displayType` is not specified, it defaults to "none".
- When calculating the berries to show, (either as a berry count on the "info" display type or as a list of berries on the "preview" display type) Celeste will find all the subnodes recursively that take the user to a specific checkpoint (if their `id` is set to a valid checkpoint index) and use those berries in order. For example:  
```yaml
text: chapterGroup
Chapters:
  - id: 0
  - Chapters:
    - id: 2
    - id: 0
```
will show the berries from the starting checkpoint, the third checkpoint, and the starting checkpoint again.
- If you need a larger skybox, you can change the size of the skybox by adding a `ReallyBigHelper_SkyboxScale` property to the `Mountain` field in `yourmap.meta.yaml` (NOT the reallybig one)  
```yaml
...
Mountain:
  ...
  ReallyBigHelper_SkyboxScale: 2.5
```
- If `icon` is not specified, it will figure itself out according to the following rules:
  - If it has any children in its `Chapters` property, the icon will be "checkpoints".
  - If it has `id: 0`, the icon will be "startpoint".
  - Otherwise, the icon will be "checkpoint".
- If `tab` is not specified (either in the tab data or the theme if there is one), it will default to "chevron", the vanilla value.
- If `iconColor` and/or `tabColor` are not specified, they will figure themselves out according to the following rules:
  - If the icon matches an icon in your themes, set the iconColor and/or the tabColor to the specified color.
  - If `iconColor` is specified but `tabColor` isn't, set `tabColor` to a lighter shade of `iconColor`
  - If `tabColor` is specified but `iconColor` isn't, set `iconColor` to a darker shade of `tabColor`
  - If neither `iconColor` or `tabColor` are specified, they will default to these colors based on the given `icon`:  

|icon|iconColor|tabColor|preview|
|-|-|-|-|
|checkpoint|172B48|3C6180|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/checkpoint.png">![](https://singlecolorimage.com/get/172B48/16x16)![](https://singlecolorimage.com/get/3C6180/16x16)|
|easy|273d5c|668dad|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/easy.png">![](https://singlecolorimage.com/get/273d5c/16x16)![](https://singlecolorimage.com/get/668dad/16x16)|
|hard|161c4a|454c85|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/hard.png">![](https://singlecolorimage.com/get/161c4a/16x16)![](https://singlecolorimage.com/get/454c85/16x16)|
|startpoint|432007|EABE26|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/startpoint.png">![](https://singlecolorimage.com/get/432007/16x16)![](https://singlecolorimage.com/get/EABE26/16x16)|
|checkpoints|311748|6F3C80|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/checkpoints.png">![](https://singlecolorimage.com/get/311748/16x16)![](https://singlecolorimage.com/get/6F3C80/16x16)|
|circle|2A5312|72975C|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/circle.png">![](https://singlecolorimage.com/get/2A5312/16x16)![](https://singlecolorimage.com/get/72975C/16x16)|
|heart|8F226D|E483B4|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/heart.png">![](https://singlecolorimage.com/get/8F226D/16x16)![](https://singlecolorimage.com/get/E483B4/16x16)|
|berry|5C151A|DA6178|<img width=70 src="https://raw.githubusercontent.com/kyfex-uwu/ReallyBigHelper/refs/heads/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/berry.png">![](https://singlecolorimage.com/get/5C151A/16x16)![](https://singlecolorimage.com/get/DA6178/16x16)|
|{other}|FFFFFF|FFFFFF|![](https://singlecolorimage.com/get/FFFFFF/16x16)![](https://singlecolorimage.com/get/FFFFFF/16x16)|

- If the current node does not have a `Mountain` given but any of its ancestors do, it will use that `Mountain`. 
- If the map's yaml file specifies a custom mountain, that mountain will be kept for display here. However, specifying custom mountains in a `reallybig.meta` file isn't supported.