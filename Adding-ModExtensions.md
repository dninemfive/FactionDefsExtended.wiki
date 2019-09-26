FactionDefs Extended primarily controls new generation through ModExtensions of base game defs. There are two ways to add these.

If you're making the mod in question, simply add the tag `<modExtensions`, then the appropriate mod extension under a `<li/>` block. For example, an extended PawnKindDef might look something like this:

```xml
<PawnKindDef>
    <defName>CustomExample</defName>
    ...
    <modExtensions>
        <li Class="D9Extended.PawnKindDefME">
            <!-- include any variables you want to control -->
        </li>
    </modExtensions>
</PawnKindDef>
```

If you're patching a mod, or a vanilla def, you'll want to use an [xpath patch](). Use `PatchOperationAddModExtension`, and include your desired mod extension under the `<value/>` tag.

```xml
<Operation Class="PatchOperationAddModExtension">
    <xpath>Defs/PawnKindDef[defName="MercenarySlasher"]</xpath>
    <value>
        <li Class="D9Extended.PawnKindDefME">
            <!-- include any variables you want to control -->
        </li>
    </value>
</Operation>
```

For a full list of available tags, see the relevant files linked below. Generally, only variables marked `public` are implemented, and comments (prefaced by `//` or `/*` and shown in gray) are ignored. You can omit any variables you don't care about, and they will be generated as the vanilla game would.

[PawnKindDef extension](https://github.com/dninemfive/FactionDefsExtended/blob/master/Source/FactionDefsExpanded/PawnKindDefME.cs)

[FactionDef extension](https://github.com/dninemfive/FactionDefsExtended/blob/master/Source/FactionDefsExpanded/FactionDefME.cs)