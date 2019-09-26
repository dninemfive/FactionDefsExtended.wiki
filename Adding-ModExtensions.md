FactionDefs Extended primarily controls new generation through ModExtensions of base game defs. There are two ways to add these.

If you're making the mod in question, simply add the tag `<modExtensions`, then the appropriate mod extension under a `<li/>` block. For example, an extended PawnKindDef might look something like this:

```xml
<PawnKindDef>
    <defName>CustomExample</defName>
    ...
    <modExtensions>
        <li Class="D9Extended.PawnKindDefME">
            <maleProportion>.49</maleProportion>
            <!-- include any more variables as needed -->
        </li>
    </modExtensions>
</PawnKindDef>
```

For a full list of available tags, see the relevant files linked below. Generally, only variables marked `public` are implemented, and comments (prefaced by `//` or `/*` and shown in green) are ignored.

[PawnKindDef extension](https://github.com/dninemfive/FactionDefsExtended/blob/master/Source/FactionDefsExpanded/PawnKindDefME.cs)

[FactionDef extension](https://github.com/dninemfive/FactionDefsExtended/blob/master/Source/FactionDefsExpanded/FactionDefME.cs)