Modules that come with the Evolve Framework.

## Custom Objects
This module creates Custom Objects defined by classes you create within the `Classes` folder under `Modules`.

#### Replication
This module supports property replication to clients. It follows the same rules as instance replication.\
*NOTE: Custom Objects are also designed to be fully compatible with Streaming Enabled.*

#### Methods
```css
new( instance Object, string Class, ... )
```
```Returns instance, ...``` alongside any additional variables returned from class defined `new`.\
Creates new `Custom Object` based on `new` constructor defined in the class specified by the second argument. Any more arguments will be passed to the user defined `new` constructor.\
<br />
```css
Wrap( instance Object, string Class )
```
```Returns customobject```\
Wraps passed Object into `Custom Object`. Allows you to transform existing instances into `Custom Objects` to retain properties and explorer hierarchy.\
<br />

```css
Clone( customobject CustomObject )
```
```Returns customobject```
<br />
<br />
```css
GetObject( customobject CustomObject )
```
```Returns instance```\
Returns base instance that the `Custom Object` wrapper is applied to.\
<br />
```css
GetClassName( customobject CustomObject )
```
```Returns string```\
Returns name of Class that the `Custom Object` was created from.\
<br />
```css
GetUUID( customobject CustomObject )
```
```Returns number```\
Returns unique ID assigned to all `Custom Objects`.\
<br />
```css
AddSearchBank( customobject CustomObject )
```
```Returns nil```
<br />
<br />
<br />


## Events
This module creates Custom Objects defined by Classes you create.

#### Methods
```css
new( string ClassName )
```
```Returns instance``` or ```Returns RBXScriptConnection```\
Creates new `Event` of type `ClassName`. Handles parenting and naming if it is an `instance`.\
This module incorporates stravant's *Good Signal* module. It offers a very performant alternative to `Bindable Event`s using the new [Task Library](https://developer.roblox.com/en-us/api-reference/lua-docs/task). Passing "Signal" to this function will create a custom `RBXScriptConnection` and return it.
<br />
<br />
<br />

## Maid
Maid class incorporated from Quenty's Nevermore. Read his documentation [here](https://quenty.github.io/api/classes/Maid.html).
<br />
<br />
<br />

## Table
#### Methods
```css
new ( string Type )
```
```Returns table```
| Type              | Description                           |
|-------------------|---------------------------------------|
| `CountedDictionary` | `#` Operator works on the returned table. Allows to easily get length of non-array. |
<br />
<br />
<br />

## typeof ( variable Entity )
```Returns string```\
This module returns a `function`. It is designed to expand on what is returned from the existing `typeof` function to allow identifying `CustomObject` and `RBXScriptConnection`.
#### Usage
```lua
--Some script

local require = require(game:GetService("ReplicatedStorage"):WaitForChild("Evolve"))

local typeof = require("typeof") --Overwrites existing `typeof` function with our extended version.
```

<br />
<br />
<br />
