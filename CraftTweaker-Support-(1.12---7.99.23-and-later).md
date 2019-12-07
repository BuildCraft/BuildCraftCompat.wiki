BuildCraft Compat (1.12.2 *only*, 7.99.23 and later) includes support for CraftTweaker. Here's a rough list of commands available to you (note: <...> denotes ingredients, {...} denotes optional parameters, [...] denotes arrays):

**Assembly Table** (mods.buildcraft.AssemblyTable)

    AssemblyTable.addRecipe(<output>, powerCostInMj, [<input1>, <input2>, ...]);
    AssemblyTable.addRecipe(name, <output>, powerCostInMj, [<input1>, <input2>, ...]);
    AssemblyTable.removeByName(recipeId);

***

``Combustion Engine`` (mods.buildcraft.CombustionEngine)

    CombustionEngine.addCleanFuel(<fluid_fuel>, powerPerTick, timePerBucket);
    CombustionEngine.addDirtyFuel(<fluid_fuel>, powerPerTick, timePerBucket, <fluid_residue>);

***