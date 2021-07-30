# Configuration
The configuration file is auto-generated after first startup and is located in the config folder as `CodedSMPUtils.xml`.

The file is an XML file, and it's easier to comprehend in a syntax highlighted text editor, such as [Sublime Text 4](https://www.sublimetext.com/),
[VS Code](https://code.visualstudio.com/) or [Notepad++](https://notepad-plus-plus.org/).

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
The `<Tag property="propValue">` is an **opening tag**.  
It has a single **property** which has a **value** of `propValue`.  
The `<ChildTagA/>` is a **child tag** of it's parent: `<Tag ..>`.  
`Some Text` is a text node, it's parent is the `<ChildTagB>`.  
The `<!-- child text -->` is a comment, it's completely ignored, but can only be located outside a tag,
meaning `<Tag <!-- comment -->>` is not allowed.

## Value types
* Boolean - `enabled`, `yes`, `true`, `y`, `1` sets it to be enabled, 
      while `disabled`, `no`, `false`, `n`, `0` or any invalid value sets it to disabled
* Integer - a whole number
* Float - a decimal number
* String - text
* [Expressions](Expressions):
  * IntegerExpression - a math operation that returns an Integer
  * BooleanExpression - a math operation that results in a Boolean or a number (`0` - false, anything else - true)
  * StringExpression - a text operation that results in a String
* Enums - can take any of the indicated string values, invalid ones throw an error:
  * TPACooldownMode - WhoTeleported | WhoInitiated | BothUsers
  * RTPAreaShape - Square | Circle
  * RTPAreaCenter - Player | Zero

If a type here is prefixed with `!` (i.e. !Integer, !String) that means it's required, otherwise it's optional.   
If a tag is postfixed with `[]`, that means that multiple of that tag can be used. Ofter referred to as an array.


## Tag summary
These are just short summaries of the tags, for more info click the tag name

### [`Locale`](Localization):
A Locale override tag, changes text sent to user

Properties: `entry` - !String  
Text Node - String

---

### [`Item`](Requirement#item):

Properties: `count` - !IntegerExpression, `consume` - BooleanExpression
Text node - !String

### [`Experience`](Requirement#experience):

Properties: `consume` - BooleanExpression
Text node - !String

### [`Advancement`](Requirement#advancement):

Text node - !String

---

### [`CodedSMPUtils`](Base-tag):
The base tag

Properties: `disable-cdtf` - String, `locale` - String  
Child tags: [`Locale[]`](Localization), [`Teleportation`](Teleportation), [`PVP`](PVP), [`Bottle`](Bottle), [`AFK`](AFK), [`NoMobGrief`](NoMobGrief)

>  ### [`Teleportation`](Teleportation):
>  Houses all teleportation related config  
>  If all sub-tags disabled, it doesn't do anything
>  
>  Properties: `boss-bar` - String, `action-bar` - Boolean, `global-cooldown` - Boolean, `allow-back` - Boolean  
>  Child tags: [`Locale[]`](Localization), [`TPA`](TPA), [`RTP`](RTP), [`Spawn`](Spawn), [`Warps`](Warps), [`Back`](Back), [`LastDeath`](LastDeath), [`Homes`](Homes)
>  
>> ### [`TPA`](TPA), [`RTP`](RTP), [`Spawn`](Spawn), [`Warps`](Warps), [`LastDeath`](LastDeath), [`Back`](Back), [`Homes`](Homes):
>> All structures have the same properties & possible child tags, with extra properties (if any) indicated below
>> 
>> Properties: `stand-still` - Integer, `cooldown` - Integer, `boss-bar` - String, `action-bar` - Boolean, `allow-back` - Boolean
>> Child tags: [`Locale[]`](Localization)
>>
>> ### [`TPA`](TPA):
>>
>> Properties: `timeout` - Integer, `cooldown-mode` - TPACooldownMode  
>> 
>> ### [`RTP`](RTP):
>>
>> Properties: `max-range` - !Integer, `min-range` - Integer, `whitelist-dims` - String, `blacklist-dims` - String, `area-shape` - RTPAreaShape, `area-center` - RTPAreaCenter  
>> 
>> ### [`Back`](Back):
>> 
>> Properties: `cost` - !BooleanExpression, `requirement-relation` - Relation, `allow-death-point` - Boolean  
>> Child tags: [`Experience`](Requirement#experience), [`Item[]`](Requirement#item), [`Advancement`](Requirement#advancement)
>> 
>> ### [`Homes`](Homes):
>> The most complex config entry, more info on stages [here](Home-stages)
>> 
>> Properties: `allow-back` - BooleanExpression, `starting` - !Integer, `max` - !Integer  
>> Child tags: [`Stage[]`](Home-stages#stage), [`AutoStage[]`](Home-stages#autostage)
>> 
>>> ### [`Stage`](Home-stages#stage):
>>> 
>>> Properties: `toGet` - !Integer  
>>> Child tags: [`Item[]`](Requirement#item), [`Experience`](Requirement#experience), [`Advancement`](Requirement#advancement)
>>> 
>>> ### [`AutoStage`](Home-stages#autostage):
>>> 
>>> Properties: `startingWith` - !Integer, `ending-with` - Integer  
>>> Child tags: [`Item[]`](Requirement#item), [`Experience`](Requirement#experience), [`Advancement`](Requirement#advancement)
> 
> ### [`PVP`](PVP):
> 
> Properties: `default-state` - Boolean, `stand-still` - Integer, `cooldown` - Integer  
> Child tags: [`Locale[]`](Localization)
> 
> ### [`Bottle`](Bottle):
> 
> Properties: `maxBottle` - Integer, `maxBottleLevels` - Integer, `minBottle` - Integer, `minBottleLevels` - Integer, `cooldown` - Integer  
> Child tags: [`Locale[]`](Localization)
> 
> ### [`AFK`](AFK):
> Controls how long the player has to be AFK for that to show up
> 
> Properties: `time` - Integer  
> Child tags: [`Locale[]`](Localization)
> 
> ### [`NoMobGrief`](NoMobGrief):
> Controls which mob griefings are disabled
> 
> Properties: `whither` - Boolean, `ghast` - Boolean, `creeper` - Boolean, `enderman` - Boolean  
> Child tags: [`Locale[]`](Localization)
