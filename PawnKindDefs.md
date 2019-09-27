`D9Extended.PawnKindME`has the following options:

| Type | Name | Description |
| --- | --- | --- |
| `List<ThingWeight>` | raceWeights | A weighted list of possible races for your pawn. If unset, uses the `PawnKindDef`'s `<race/>` tag. NOTE: even though ThingWeights support gender, as a consequence of the pawn generation code, you cannot have gendered weights for races. |
| `float` | maleProportion | Proportion of generated pawns of this PawnKind which will be male. 0 means all female, 1 means all male. |
| `SimpleCurve` | ageCurve | A curve which is evaluated when generating a pawn's age based on a random variable. Uses Rand.ByCurve(), so the scale doesn't matter. |
| `List<ThingWeight>` | WeaponWeights | A weighted list of possible weapons for your pawn. Ignores vanilla weapon purchasing mechanics. **NOT YET IMPLEMENTED** |
| `List<ThingWeight>` | ApparelWeights | A weighted list of possible apparel for your pawn. Ignores vanilla apparel purchasing mechanics. **NOT YET IMPLEMENTED** |
| `List<SkillRange>` | SkillRanges | A list of skill ranges, overriding vanilla generation for that skill. Actual range is determined by an internal `IntRange`, while trait degree (e.g. Depressive vs Pessimist vs Optimist vs Sanguine) is determined by a `SimpleCurve`. Note: unless you set the `<clamp/>` value to True, the skill may go out of the specified range based on the pawn's backstory and traits. |