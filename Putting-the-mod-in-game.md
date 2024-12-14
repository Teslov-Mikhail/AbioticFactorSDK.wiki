### Preparation
There's a lot of ways to make custom content load in Unreal Engine games, even using built-in commands.
But simplest and most efficient is for sure [UE4SS](https://www.nexusmods.com/abioticfactor/mods/35).
Download this lil' fella and install it according to instructions from it's Nexus page.

### Setting up the mod
First things first, create a directory for your mod in the `Mods` directory in your AbioticFactor project.
Call it something nice, let's say `TestMod`.

Now, right-click inside of the directory and create a new `Blueprint Class`. Pick `Actor` as the Parent Class.

Now, open it up, go to the Event Graph and remove everything. Right-click in empty space and `Add Custom Event...`.
Create two of these, call one `PreBeginPlay` and `PostBeginPlay`. You'll only really use `PostBeginPlay`, it fires after the level is loaded and ready. Aaaand they're both called on every level load. I mean, the "main" level load, so MainMenu or Facility.

Now, to actually make the files pack properly, select all assets you've added, right-click, go to `Asset Actions`, then press `Assign to Chunk...` and select a number. Any number will work, from example files I've added to the project, `TeslovMod` is 69 ( hehe ).

Now to actually package your project, click the `Platforms` button, should be around middle of your screen at on the top bar, then `Windows`, then `Package Project`. Select a location and boom, done.

### Putting the generated files in the game
Packaging will generate a "game" for you, go into it's directory, then `AbioticFactor/Content/Paks`. There you'll see `pakchunkX-Windows` files. Probably three of them for each number. Take the ones with the ID you specified earlier, and drop them into `.../AbioticFactor/AbioticFactor/Content/Paks/LogicMods/` in your steamapps. 
Change the name to the name of your mod and that's it really. When you launch the game, your ModActor will be added to each loaded level and do the magic you specified in the Custom Events.