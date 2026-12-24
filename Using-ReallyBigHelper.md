
## Specifications

To have your map use a custom chapter page, create a `mapname.reallybig.meta.yaml` file in the same directory as your map called `mapname.bin`. This file can have X objects in it: a `Theme`, an `EndScreens`, a `Mountain`, and a `Checkpoints`.

```yaml
Theme:
    someIdentifier:
        TabColor: ff0000
        IconColor: 00ff00
    anotherIdentifier:
        IconColor: 000000
    ...
EndScreens:
    secret:
        Atlas: "Endscreens/kyfex/my_map"
        Layers:
          - ...
    ...
Mountain:
    ...
Chapters:
  - ...
  - ...
```
<sup>What your `reallybig.meta.yaml` might look like.</sup>

To see how to define or use the Theme, the EndScreens, or a Mountain, visit their pages.

The `Checkpoints` object should be a list of checkpoints, and a checkpoint has a bunch of different properties. If you want to dive in, here's how the average `Checkpoints` might look:

```yaml
Checkpoints:
  - DialogKey: chapter_group
    IconColor: ff0099
    Icon: circle
    DisplayType: info
    Checkpoints:
      - ...
      - ...
  - CheckpointId: 2
    DialogKey: chapter_two_name
    IconColor: 0099ff
    Icon: heart
    DisplayType: preview
  - ...
```
<sup>A checkpoint folder, and another checkpoint that takes you to checkpoint 2.</sup>

## Checkpoint properties:

### Common properties

- `CheckpointId`: the number of the checkpoint to take the player to, if they select this checkpoint. In Lönn, you can see the number of a checkpoint by right clicking it to bring up the edit box. (Look for the Checkpoint ID field)
- `DialogKey`: part of the dialog key for this checkpoint, when it's hovered on the chapter panel. If your `DialogKey` is "checkpointDialogKey",  you should have the entry `ReallyBigHelper_yourname_yourmap_checkpointDialogKey= Checkpoint Name` in your translation file. (english.txt, most likely)
- `TabColor` and `IconColor`: the colors your checkpoint tab and checkpoint icon will be tinted, respectively. These should be hex colors without a leading # or 0x . These default to white, or are taken from the theme when applicable.
- `TabTexture` and `Icon`: the textures to show for your checkpoint tab and the icon inside, respectively. If you're using a custom icon, place the icon in `yourmod/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons/yourname/yourmap/` and use the , or if you're using a custom tab, place the tab texture in `yourmod/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/tabs/yourname/yourmap/`Otherwise, your icon options can be found here (along with their default theme colors) and your tab options can be found here.
- `DisplayType`: what info your checkpoint will display when it's hovered. It should be one of 3 options: `info` (whether a heart is collected and how many deaths and strawberries you have), `preview` (a polaroid picture, with your collected berries), or `none` (guess what this shows). `none` is the default.
- `Checkpoints`: any subcheckpoints that this checkpoint might hold. If `Checkpoints` is set, selecting this checkpoint won't enter the level but will open this checkpoint like a folder, revealing the subcheckpoints inside. This overrides `CheckpointId`; you should only have one or the other on a checkpoint.

### Other properties

- `Large`: whether or not this checkpoint should be displayed bigger than normal. Used for the "CLIMB" checkpoint and the B- and C-sides checkpoints.
- `PanelColor`: a list of different panel colorings and when they should display. Currently, this is how you'd tint your checkpoint golden after collecting a golden berry. A panel color can have 3 properties: `Texture`, `TopTexture`, and `Berry`. `Texture` and `TopTexture` are paths to the textures to show when this coloring should show (starting from the `yourmod/Graphics/Atlases/Gui` folder), and `Berry` is a special berry name. If `Texture` is set and `TopTexture` is not, ReallyBigHelper tries to find an appropriate `TopTexture`. If `Berry` is set and `Texture` is not, ReallyBigHelper tries to find both an appropriate `Texture` and `TopTexture` based on the `Berry`.
    **/!\\ Note** that you will need to declare a `SpecialBerries` property as well for this to have any effect
- `SpecialBerries`: a list of special berries that should "count" for this checkpoint when calculating berry counts and `PanelColor` and showing the heart, if a matching `ShowChapterWhen` is specified. Each special berry in the list should have 2 properties: a `CollectedCheckpoint` and a `Type`. `CollectedCheckpoint` is the number of the checkpoint this berry is expected to be redeemed during (the checkpoint where it turns into points, not the checkpoint you start holding it), and `Type` is the special berry type that it is.
```yaml
SpecialBerries:
  - CollectedCheckpoint: 4
    Type: gold
  - CollectedCheckpoint: 8
    Type: platinum
...
```
<sup>An example `SpecialBerries`</sup>
- `DeathIcon`: the path to the icon to display instead of the regular death icon (starting from the `yourmod/Graphics/Atlases/Gui/collectables/ReallyBigHelper` folder). Your default icon options can be found here.
- `StrawberryIcon`: the path to the icon to display instead of the regular strawberry icon (starting from the `yourmod/Graphics/Atlases/Gui/collectables/ReallyBigHelper` folder). To display the gold berry, use "/gold".
- `Mountain`: the mountain state to transition to when hovering over this checkpoint. See the Mountain page for more info.
- `ShowChapterWhen`: wip kinda. will be overhauled
- `HeartTexture`: the entry in `SpritesGui.xml` to show instead of the crystal heart, when this checkpoint should show a crystal heart. **/!\\ Note** that the sprite must have the `spin` animation, otherwise the game will crash i think.
- `MhhHeartId`: The "Heart Name" of the Multiheart Helper heart modifier to use as the heart for this checkpoint. If this is set (and `ShowHeartWhen` is "default" or undefined), this checkpoint will only show the crystal heart if this Multiheart Helper heart is collected. To retexture the heart on the checkpoint, use `HeartTexture`.
- `ShowHeartWhen`: the case in which to show the crystal heart on this checkpoint. It can be one of 4 values:
    - `default` (the default, when  `ShowHeartWhen` is undefined): vanilla behavior. If `MhhHeartId`, only shows the heart when that Multiheart Helper heart is collected.
    - `moonberry`: if a moonberry specified in `SpecialBerries` is collected.
    - `all children`/`any children`: if all of this checkpoint's children or any of them should show their heart (according to their `ShowHeartWhen`s), respectively.