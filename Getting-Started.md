Here I will show you basic usage of the framework so you can grasp some sort of workflow.
## Using the Module Loader
At the core of Evolve is the module loader. You should require it at the beginning of every script.
```lua
local require = require(game:GetService("ReplicatedStorage"):WaitForChild("Evolve"))
```
It's not the prettiest line of code but it allows us to then require our modules very easily.
```lua
local CO = require("CustomObjects")
```

## Create a Class
The first thing you need to do is make a class. You can easily do this by using the `Create Class` button in the plugin.\
![](https://media.discordapp.net/attachments/692227064203575297/905868079983099954/unknown.png)\
With this opened, we can see a field to name our class and designate specific modules to be visible on `Server`, `Client` or have both share the same class(`Shared`). `Parent to selection` can be used for creating subclasses.\
<img width="220" alt="image" src="https://user-images.githubusercontent.com/70859111/140442763-de4a8ab3-ec25-4b33-bb4a-dd04b2f12534.png">\
Once clicking `Create Class`, your selection will be automatically placed on the new class. This operation will create a new `Folder` and two modules(since we only selected two of the three types).\
<img width="220" alt="image" src="https://user-images.githubusercontent.com/70859111/140443541-fe61a787-b212-49c7-818a-ae11ded68f3f.png">
```lua
--Door Class Server Module Script
local Door = {}

local require = require(game:GetService("ReplicatedStorage"):WaitForChild("Evolve")) --Require module loader

local Events = require("Events")

function Door.new(self, Color) --Called every time Custom Object is created.
   self:Initialize() --Schedules `Initialize` function to be called after `new` function returns.
   local newDoor = Instance.new("Part")
   newDoor.BrickColor = Color --Parameters are passed through to this constructor.
   
   self.OpenStatus = false --Set initial property values.
                           --Set them here instead of `Initialize` to avoid unnecessary state-changed events firing.
   
   return newDoor --Returns an Instance of which wrapper will be applied to.
end

function Door:Initialize(maid) --Called every time CustomObject is created using this class after 'new' function
                               --if `Initialize` function is called in `new` function or whenever called manually.
   self.Knob = Instance.new("Part",workspace)
end


--Below are user defined properties of the class--

Door.Opened = Events.new("Signal") --Create new Custom Signal

function Door:Open()
   self.OpenStatus = true
   self.Opened:Fire()
end

function Door:Close()
   self.OpenStatus = false
end

function Door:IsOpen()
   return self.OpenStatus
end

return Door
```
You are half way there! Now we just need to create our Door using the class module we created.
```lua
--Some script

local require = require(game:GetService("ReplicatedStorage"):WaitForChild("Evolve")) --Require module loader
local CO = require("CustomObjects") --Require "CustomObjects" module

local redDoor = CO.new("Door",BrickColor.new("Bright Red")) --Returns new Part that is red wrapped with our class!
--This is when 'Initialize' within our class is called.

print(redDoor:IsOpen()) --prints 'false' since we initialized the variable as false in our class.

redDoor:Open()

print(redDoor:IsOpen()) --prints 'true' since variable is set to true in code above.

redDoor.OpenStatus = false --since the variable is assigned as a property of the Door we can skip using the function and set the value ourselves.

print(redDoor:IsOpen()) --prints 'false'
```

## Replication
Let's look at the client side of this class:
```lua
--Door Class Client Module Script

local Door = {}

local require = require(game:GetService("ReplicatedStorage"):WaitForChild("Evolve")) --Require module loader

function Door.new(self)
   self:Initialize() --Make sure object is automatically initialized after this function.
end

function Door:Initialize(maid) --Called every time CustomObject is created using this class after 'new' function
                               --if `Initialize` function is called in `new` function or whenever called manually.
   maid:GiveTask(self.Knob:Observe(function(observeMaid) --Give maid observe connection and provide a handler to-
							 --manually initialize Door.Knob everytime it streams in.
   	--self.Knob.Value:Initialize()
   	--self.Knob.Value is actually BasePart(for simplicity) but if it were a CustomObject I would uncomment above line.
   	print("Knob loaded:",self.Knob.Value)
   end))
   	
   print("Door client initialized")
end

function Door:ClientFunction()
   print("Door client function called")
end

return Door
```
Since replication is an asynchronous process, to avoid the `CustomObject` Knob from automatically running the `Initialize` class function, we don't call it within the Knob class' `new` function. Instead, we call it within our door class whenever it is streamed in through the `Observe` function of the provided `Stremable`. This allows us to have syncronized control over when Knob is `Initialize`'d. \
\
Our Door is currently parented to nil. Thus, we must parent it to a replicated directory such as `workspace` to allow the client to synchronize with its state and run any corresponding code.

```lua
--Continuation of script block above

redDoor.Parent = workspace --Parenting Door to workspace(replicated directory) will trigger replication to the client

wait(1)
redDoor.Test = true
```

Now let's get into how we reference our replicated `CustomObject` on clients.
```lua
--Some localscript

local require = require(game:GetService("ReplicatedStorage"):WaitForChild("Evolve")) --Require module loader
local CO = require("CustomObjects") --Require "CustomObjects" module

local redDoor = CO.Wrap(workspace:WaitForChild("Door")) --Without a specific class specified as the second argument, yields-
					                --until Custom Object finished replicating onto client.
                 
Door:ClientFunction() --prints 'Door client function called'


print(Door:Await("Test")) --after yield, prints 'true'

```

## Removal
Effectively cleaning up `CustomObjects` on removal is important to avoid memory leaks.\
We can do this using a `Maid` provided through our `Initialize` function. A fresh `Maid` is provided whenever the CustomObject is streamed in/created.

#### What constitutes removal?
Alongside `Destroy()` and `Remove()` being called on a `CustomObject`, it's important to note that parenting a `CustomObject` to `nil` also triggers removal related processes(this happens either manually or more commonly when an `CustomObject` is streamed out). \
Here is a simple example preparing a `CustomObject` for removal:
```lua
--Door Class Client Module Script

...

function Door:Initialize(maid)
    ...
    
    maid:GiveTask(self.Opened:Connect(function() --Giving maid Signal to later clean
       ...
    end)) --Connection will be cleaned when `CustomObject` is streamed out / Destroy()'ed
    
end
```
