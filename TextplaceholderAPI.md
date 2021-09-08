Starting from PlayerEx version 3.0.2, TextplaceholderAPI is being supported. This means that PlayerEx natively comes shipped with some placeholders, ready for use:

 - `%playerex:level`
   - This displays a player's level (provided they have the Level attribute, else displays 0).
 - `%playerex:level_top_1%`
   - This displays the player's name whose level is the highest on the server. The specific implementation is `PlayerEntity#getName`.
 - `%playerex:level_top_2%`
   - This displays the player's name whose level is the second highest on the server. The specific implementation is `PlayerEntity#getName`.

... repeated ...

 - `%playerex:level_top_10%`
   - This displays the player's name whose level is the tenth highest on the server. The specific implementation is `PlayerEntity#getName`.