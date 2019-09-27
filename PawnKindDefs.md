`D9Extended.PawnKindME`has the following options:

| Type | Name | Description | Example |
| --- | --- | --- | --- |
| List<ThingWeight> | raceWeights | A weighted list of possible races for your pawn. If unset, uses the `PawnKindDef`'s `<race/>` tag. NOTE: even though ThingWeights support gender, as a consequence of the pawn generation code, you cannot have gendered weights for races. | ```<raceWeights><br/>    <li><br/>        <def>Human</def><br/>


        <weight>100</weight>
    </li>``` | 