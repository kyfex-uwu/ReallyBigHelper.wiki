Example file:
```yaml
Theme:
    kyfex/mymap/custom_icon:
        IconColor: ff0000
        TabColor: cdf0ed
    kyfex/mymap/custom_icon_2:
        IconColor: ac4093 #without a TabColor, it defaults to a lighter version of IconColor
Mountain:
    Select:
        Position: [ -5.008, 3.921, 12.304 ]
        Target: [ -3.912, 4.244, 10.663 ]
    Cursor: [ 0, -50, 0 ]
EndScreens:
    normal:
        Atlas: "Endscreens/kyfex/mymap"
        Offset: [ 0.0, 0.0 ]
        Start: [0.0, 800.0]
        Layers:
          - Type: "layer"
            Images: [ "background" ]
            Position: [ 0.0, 0.0 ]
            Scroll: [ 0 ]
            Scale: 3
        MusicBySide:
          - event:/kyfex/mymap/map_finish
          - event:/kyfex/mymap/map_finish
          - event:/kyfex/mymap/map_finish
    evil: # use the set endscreen trigger, and set it to "evil"
        Atlas: "Endscreens/kyfex/mymap"
        Offset: [ 0.0, 0.0 ]
        Start: [0.0, 800.0]
        Layers:
          - Type: "layer"
            Images: [ "evil_background" ]
            Position: [ 0.0, 0.0 ]
            Scroll: [ 0 ]
            Scale: 3
        MusicBySide:
          - event:/kyfex/mymap/map_finish_evil
          - event:/kyfex/mymap/map_finish_evil
          - event:/kyfex/mymap/map_finish_evil
Chapters:
  - Icon: /play
    Large: Yes
    TabColor: 3c6180
    DisplayType: info # info, none
    HeartTexture: kyfex_mymap_customheart
    ShowHeartWhen: all children
    DialogKey: /MENU_BEGIN # vanilla dialog key, because it's prefixed with /
    SpecialBerries:
      - CollectedCheckpoint: 7
        Type: gold # silver, platinum, moon
    PanelColor:
      - Berry: gold # silver, platinum
    Chapters:
      - ChapterId: 0
        DeathIcon: red # blue, red, yellow
        DialogKey: start #ReallyBigHelper_kyfex_mymap_start= Starting Checkpoint
        DisplayType: preview # info, none
        Icon: kyfex/mymap/custom_icon # this pulls the colors from above
        # more icons: https://github.com/kyfex-uwu/ReallyBigHelper/tree/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/icons
        # vanilla icons: https://github.com/kyfex-uwu/ReallyBigHelper/blob/94516645eac4d2d6968cbf52f5df71c0c4a95af3/Source/ChapterMetadata.cs#L47-L70
        TabTexture: chevron # https://github.com/kyfex-uwu/ReallyBigHelper/tree/main/Graphics/Atlases/Gui/areaselect/ReallyBigHelper/tabs
        Mountain: # https://github.com/EverestAPI/Resources/wiki/Overworld-Customisation
            Select:
                Position: [ -0.798, 0.904, 7.886 ]
                Target: [ -0.302, 1.346, 5.999 ]
            Zoom:
                Position: [ -0.425, 2.320, 1.658 ]
                Target: [ -0.488, 2.345, -0.341 ]
            Cursor: [ -0.894, 1.126, 6.770 ]
```