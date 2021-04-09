# Configuration
The configuration file is auto-generated after first startup and is located in the config folder as `FabricSMPUtils.xml`.

The file is an XML file, and it's easier to comprehend in a syntax highlighted text editor, such as [Sublime Text 3](),
[VS Code]() or [Notepad++]().

To disable a module, just comment it out by surrounding it with `<!--` and `-->`.
The aforementioned editors have shortcuts for doing that: `shift` + `/` on selected text in Sublime and VScode.

## Terms used:
```xml
<Tag property="propValue">
  <ChildTagA/> <!-- self closing tag -->
  <ChildTagB>
    Some Text <!-- child text -->
  </ChildTagB>
</Tag> <!-- closing tag -->
```
The `<Tag ..>` is an **opening tag**.  
It has a single **property** which has a **value** of `propValue`.  
The `<ChildTagA/>` is a **child tag** of it's parent: `<Tag ..>`.  
`Some Text` is a text node, it's parent is the `<ChildTagB>`.  
The `<!-- child text -->` is a comment, it's completely ignored, but can only be located outside a tag.
I.E. `<Tag <!-- comment -->>` is not allowed.

## Value types
* Boolean - `enabled`, `yes`, `true`, `y`, `1` sets it to be enabled,
 while `disabled`, `no`, `false`, `n`, `0` sets it to disabled
* Integer - a whole number
* Float - a decimal number
* String - text
* [Expressions]():
  * IntegerExpression - a math operation that returns an Integer
  * BooleanExpression - a math operation that results in a Boolean or a number (`0` - false, anything else - true)

If a type here is prefixed with `R` (i.e. RInteger, RString) that means it's required, otherwise it's optional.   
If a tag is postfixed with `[]`, that means that multiple of that tag can be used.

## Tags
These are just short descriptions of the tags, for more info click the tag name

### `FabricSMPUtils`
This is the base tag, it has no properties

### [`Locale`]()
A Locale override tag, changes text sent to user

Properties: `entry` - RString  
Text Node - RString

### [`Teleportation`]()
Houses all teleportation related config  
If all sub-tags disabled, it doesn't do anything

Properties: `boss-bar` - String, `action-bar` - Boolean, `global-cooldown` - Boolean, `allow-back` - Boolean  
Child tags: [`Locale[]`](), [`TPA`](), [`RTP`](), [`Spawn`](), [`Back`](), [`Homes`]()

### [`TPA`]()

Properties: `timeout` - Integer, `stand-still` - Integer, `cooldown` - Integer, `boss-bar` - String, `action-bar` - Boolean, `allow-back` - Boolean  
Child tags: [`Locale[]`]()

### [`RTP`](), [`Spawn`]()
Both structures have the same properties & possible child tags

Properties: `stand-still` - Integer, `cooldown` - Integer, `boss-bar` - String, `action-bar` - Boolean, `allow-back` - Boolean  
Child tags: [`Locale[]`]()

### [`Back`]()

Properties: `cooldown` - Integer, `cost` - RBooleanExpression  
Child tags: [`Locale[]`](), [`Experience`](), [`Item[]`]()

### [`Homes`]()
The most complex config entry, more info on stages [here]()

Properties: `stand-still` - Integer, `cooldown` - Integer, `boss-bar` - String, `action-bar` - Boolean, `allow-back` - Boolean  
Child tags: [`Locale[]`](), [`Stage[]`](), [`AutoStage[]`]()

### [`PVP`]()

Properties: `default-state` - Boolean, `stand-still` - Integer, `cooldown` - Integer  
Child tags: [`Locale[]`]()

### [`Bottle`]()

Properties: `maxBottle` - Integer, `maxBottleLevels` - Integer, `minBottle` - Integer, `minBottleLevels` - Integer, `cooldown` - Integer  
Child tags: [`Locale[]`]()

### [`AFK`]()
Controls how long the player has to be AFK for that to show up

Properties: `time` - Integer  
Child tags: [`Locale[]`]()

### [`NoMobGrief`]()
Controls which mob griefings are disabled

Properties: `whither` - Boolean, `ghast` - Boolean, `creeper` - Boolean, `enderman` - Boolean  
Child tags: [`Locale[]`]()