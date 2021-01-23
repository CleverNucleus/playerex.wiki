# Adding Tooltips

In the gui screen, *Player Attributes*, includes a feature that shows information about an attribute when the mouse is hovered over it. An example is Constitution, which when hovered over shows *+1 Health* and *+1% Knockback Resistance*. The PlayerEx API includes access to these tooltips. 

Following our MANA example, it makes sense to add a tooltip to Intelligence that says something like *+1 Mana*. This is done through `com.github.clevernucleus.playerex.api.client.ClientReg#addTooltip`. This takes two arguments: a `ResourceLocation` which refers to the registry name of the attribute that will have a tooltip added (`IPlayerAttribute#registryName`) and a `BiFunction<PlayerEntity, IPlayerAttributes, String>`, where the string output will be displayed on the tooltip. 

Shown below is how we add the tooltip *+1 Mana* to the Intelligence attribute seen on the *Player Attributes* screen:

```
public static void clientSetup(final net.minecraftforge.fml.event.lifecycle.FMLClientSetupEvent event) {
    event.enqueueWork(() -> {
        ClientReg.addTooltip(MyMod.MANA.registryName(), (player, cap) -> {
            TranslationTextComponent text = new TranslationTextComponent(MyMod.MODID + ".attribute.mana");

            return text.getString();
        });
    });
}
```

Notice that we use this in the `FMLClientSetupEvent` event, as this is a client only thing. Also, `FMLClientSetupEvent#enqueueWork` **must** be used here.

In the lang file, `en_us.json` for example, add the following entry:
```
"mymod.attribute.mana": "+1 Mana"
```
That is all that is needed; now the hover tooltip for Intelligence will contain *+1 Mana*.