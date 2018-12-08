# Trident Projects
To work with Trident you'll need to organize your files in a specific directory layout similar to that of data packs and resource packs. Inside the project directory, there will usually be three files: a `datapack` folder, a `resources` folder and a `.tdnproj` file. The first two are self-explanatory: the contents of the data pack, and the contents of the resource pack, respectively. The `.tdnproj` is a json file with several properties you may want to edit to fit with your project.

Most of the Trident code will go in the `datapack` folder, inside the functions folder of any namespace. As a refresher, a data pack structure goes as follows:
* datapack [root folder]
    * pack.mcmeta
    * data
        * [namespace]
            * functions
            * advancements
            * tags
                * blocks
                * fluids
                * items
                * functions
                * entity_types
            * loot_tables
            * structures

Inside the [namespace]>functions folders, you can place your function files as you normally would. The only exception is that functions you want to process with Trident will have the extension `.tdn` instead of `.mcfunction`.

## TDN Files
Every regular function file is a perfectly valid Trident file (with some exceptions, as most command validation is done at compile time by Trident instead of Minecraft at runtime)

### Multiline commands
Right off the bat you might notice that commands can be spread across multiple lines, and this is no mistake. Wherever it makes sense, you can break a line. This means you can spread NBT, text components, or even execute modifiers across multiple lines, like so:

```
execute as @a 
    at @s 
    if score @s pmot_x matches 1.. 
    positioned ~-0.5 ~ ~ 
    run function aether:util/summon_pusher

execute if entity @s[
    nbt={
        Marker:1b,
        Invisible:1b,
        Invulnerable:1b,
        Tags:["sync_model"]
    }] run function aether:entities/general/sync_model
```

### Execute omission
For sake of brevity, you won't have to type `execute` every time you want to change the execution context of a command. You can omit the `execute` and even the `run` keyword. Note that **if you do omit the leading `execute` command, you won't be able to use an empty execute command** (for instance, `execute store result score total global if entity @a`), since commands can spread over multiple lines and the parser wouldn't know whether to separate the commands.

```
as @e[tag=model_holder] if score @s id = MODEL_LINK global tag @s add temp
```

### Verbatim commands
Because the syntax of all commands is, in a way, hard-coded into the compiler, this may prevent you from using newly-added commands from Minecraft snapshots right away, until Trident is updated. Trident gives you a temporary workaround for that. Verbatim commands are commands that start with a forward slash '/' at the beginning of the line, and will output the entire command as-is into the function without any processing from Trident. You will not be able to use variables or other features of the language in this command, however.

### Directives
Trident defines a set of directives you can use at the very beginning of your function to describe certain behaviors. They must be used at the beginning of the line, prefixed by `#:`, to distinguish it from a regular comment. These directives are as follows:
1. `on compile` This specifies that the function this is in must be analyzed first. Any functions that are marked with `on compile` will be read before any functions without it. This also makes this function not export, as it will not be able to hold any commands, only Trident instructions and variables.
2. `require <path to function>` This specifies that the function specified must be analyzed before this one, and any local variables from that function must be also accessible to this function. Circular references are not allowed, and will throw an error.
3. `tag <tag>` This specifies that the function should be given the specified tag. This is useful for functions that should be run every tick, such that you only need to add `#:tag tick` or `#:tag minecraft:tick` at the beginning of the same function instead of going to another file to add it. This also works with non-standard function tags, and the function tags will be created if they don't already exist.

### Objectives
Trident also takes care of you the creation of objectives; they are simply added into a list as they are used, and created once from one auto-generated function that runs on data pack reload.

If you attempt to use a scoreboard objective without defining it, you will be shown a warning, indicating you should `register` it first. More on that later.

You can do `register objective [objective name]` to register that objective. By default, it will create a dummy objective. For a different objective criterion or display name, use `register objective [objective name] (criteria) (display name)`.
Both criteria and display name are optional and are not required to be specified.

This does not replace the `scoreboard objectives add` command, however. If you include that command in a function, that command will be embedded into the function without any issue (and it will also silently register it so you don't get a warning next time you use the objective)

## Trident Instructions
Trident includes a set of instructions that interact with the Compiler, rather than output a certain command into the function. These are:

### `register objective`
As shown above, `register objective [objective name] (criteria) (display name)` adds an objective to an internal list, which will then have its `scoreboard objectives add` command added into an automatically-generated function that runs on data pack reload.

### Variables
You can declare a variable with `var [name] = [value]`. Possible values are integers, real numbers, string literals (surrounded by quotes), booleans, entity selectors/player names, blocks (including blockstates and nbt), items (including nbt), coordinates, NBT compounds, NBT paths and text components.

There may be some instances you try to declare a variable of a certain type, but because of an ambiguity in the syntax, Trident declares it as another type (take for instance, a player name and an NBT path). To clear up ambiguity between what data type you're trying to define the variable as, use the following syntax to declare it (angle brackets included): `var [name] <[type]> = [value]`. Accepted type literals are `integer`, `real`, `string`, `bool`, `entity`, `block`, `item`, `coordinates`, `nbt_compound`, `nbt_path` and `text_component.

For example:
`var fakeplayer <entity> = true`
will declare a variable called `fakeplayer` of type `entity` that holds the value `true`, as in, the **player name** "true".

To use a variable in a command simply prefix it with `$`, like so: `$fakeplayer`. Alternatively, surround the name with curly braces: `${fakeplayer}` to avoid any ambiguity with the surrounding command.

`scoreboard players set ${fakeplayer} const 42`

### `register entity`
WIP