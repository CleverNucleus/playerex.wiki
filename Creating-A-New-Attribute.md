# Creating A New Attribute

To create a new attribute, five things are required: 

 - `net.minecraft.util.ResourceLocation`
 - `java.util.UUID`
 - `com.github.clevernucleus.playerex.api.Limit`
 - `com.github.clevernucleus.playerex.api.attribute.IPlayerAttribute.Type`
 - `net.minecraft.entity.ai.attributes.Attribute`
 
The `ResourceLocation` should be comprised of your **modid** and your attribute **name**. This is used as a registry name and does not change. The `UUID` is used in the dynamic modifier system. The `Limit` is a data holding object, and is not used by PlayerEx, but it exists to provide extra data about the attribute to the developer; it holds an increment, minimum, maximum and weight value. The `Type` defines the attributes behaviour - more on this later. Finally, the `Attribute` is a fully defined vanilla attribute.

Attributes can be registered with: `com.github.clevernucleus.playerex.api.attribute.PlayerAttributes#registerAttribute`. Ideally, this is statically defined in one field.

For example, we will add a Mana Attribute.

```
public class MyMod {
    public static final String MODID = "mymod";
    
    public static final IPlayerAttribute MANA = PlayerAttributes.registerAttribute(
        new ResourceLocation(MyMod.MODID, "mana"),
        UUID.fromString("225c0591-caba-499d-9c4a-243e0da6d32b"),
        Limit.hold(1D, 0D, 100D, 0.7D),
        IPlayerAttribute.Type.ALL,
        () -> (new RangedAttribute("attribute.name." + MyMod.MODID + ".mana", 10D, 0D, 100D)).setShouldWatch(true)
    );
}
```

Lets go through this term by term: the first term, we've defined a `ResourceLocation` with our modid and attribute name (mana). The second term, `UUID`, we've defined using a pre-generated string (``UUID#randomUUID`` should **not** be used here). The third term, `Limit`, is defined using the `Limit#hold` method - inside this we have set our increment, minimum, maximum and weight value (which must be between 0 and 1); if your attribute is not to be used ingame, and instead is just a data parameter, you can use `Limit#none`, which sets all values to 0D. The fourth term, `Type`, defines the attribute behaviour: the Types are `Type#ALL`, `Type#GAME` and `Type#DATA`; if your attribute is not an interactable ingame attribute and just used for data storage, use `DATA`; if your attribute is present ingame and is an already registered vanilla/modded attribute, use `GAME`; if your creating a new vanilla attribute for the first time, use `ALL`; if in doubt, use `ALL`. Finally, the last term: a `Supplier<Attribute>`; a supplier is used here in case the input attribute is null due to delayed initialisation (note that the supplier should never be null) - if these are new attributes, like shown above, they are automatically registered with Forge by the API. Be aware that if this is a new attribute, the `Type` should be `ALL`.

Next, a display name should be defined in the local language file. In `en_us.json` for example, add the json entry:

`"attribute.name.mymod.mana": "Mana"`

That's it, the attribute has now been registered to the game.