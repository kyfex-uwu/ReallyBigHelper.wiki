If you want to use Multiheart Helper in your map along with this helper, you can display any heart on a node.

To do this, there are 2 extra fields on a node you should specify: 
- `MHH_HeartID: string`
- `MHH_HeartXMLPath: string`

where `MHH_HeartID` is the "Heart Name" field of the Multiheart Modifier, and `MHH_HeartXMLPath` is the xml name of the sprite to render when displaying the heart on the chapter select screen. (The vanilla XML can be found at Celeste/Content/Graphics/SpritesGui.xml, and the sprites are `heartgem0`, -`1`, and -`2`.)

For example, if you wanted to display a custom Multiheart with a "Heart Name" of "custom_red" and using the default vanilla red heart, the fields would be:
- `MHH_HeartID: custom_red`
- `MHH_HeartXMLPath: heartgem1`

If you're using a custom sprite for your heart on the chapter select screen (you probably are) your sprite name should follow the format `YourName_YourMap_spritename` (or something similar to that) to avoid collisions.