# Modifier Functions

Modifier Functions are essentially the same concept as Adder Functions, but they hook into `IPlayerAttributes#applyModifier` and `IPlayerAttributes#removeModifier` instead of `IPlayerAttributes#add`.

If an adder function is registered to an attribute, that does not mean that when an ADDITION type attribute modifier is applied the adder function will run - instead, we have modifier functions. Generally, if an adder function is registered to an attribute, its equivalent modifier function should be registered as well (to maintain consistency). 

The five attributes Constitution, Strength, Dexterity, Intelligence and Luckiness all have modifier functions registered - Constitution's modifier function is set up such that when an attribute modifier is applied/removed, the same attribute modifier (*with specific multiplied values*) is also applied/removed to Maximum Health and Knockback Resistance.

Note that much like adder functions, where the function is set so that it behaves regardless of addition/subtraction, modifier functions must behave regardless of application/removal.

Following our MANA example, below shows how we register a modifier function to the Intelligence attribute to maintain consistency with the adder function we registered previously:

```
public static void commonSetup(final net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent event) {
    event.enqueueWork(() -> {
        PlayerAttributes.registerModifier(PlayerAttributes.INTELLIGENCE.registryName(), (player, func, modifier) -> {
            // for every modifier applied/removed to INTELLIGENCE, the same modifier is applied/removed for MANA as well
            func.apply(player, MyMod.MANA, modifier);
        });
    });
}
```

Note that the modifier function is also registered in `FMLCommonSetupEvent`, and that `func.apply(...)` is not the same as *applying* a modifier, instead this is a custom `TriFunction<PlayerEntity, IPlayerAttribute, AttributeModifier, IPlayerAttributes>` implemented by the API. 

In the adder functions example, we showed how to use the diminishing returns helper method in `Util` - a helper method exists for diminishing returns usage for modifier functions as well:

```
public static void commonSetup(final net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent event) {
    event.enqueueWork(() -> {
        PlayerAttributes.registerModifier(PlayerAttributes.INTELLIGENCE.registryName(), (player, func, modifier) -> {
            // for every modifier applied/removed to INTELLIGENCE, the same modifier is applied/removed for MANA as well,
            // if the modifier is ADDITION, diminishing returns is applied with limit 100
            Util.apply(func, player, MyMod.MANA, modifier, 1D, 100D);
        });
    });
}
```

Note the helper method `Util#apply`, which takes in the arguments `TriFunction<...>`, `PlayerEntity`, `IPlayerAttribute`, `AttributeModifier`, a *multiplier* and a *limit*. The multiplier is a coefficient that multiplies the value of the attribute modifier, while the limit is used for calculations involving diminishing returns. This method differentiates between attribute modifiers of type **ADDITION** and anything else. If the attribute modifier is ADDITION, diminishing returns calculations are applied. The multiplier is applied regardless of the attribute modifier's operation.

```
public static void commonSetup(final net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent event) {
    event.enqueueWork(() -> {
        PlayerAttributes.registerModifier(PlayerAttributes.INTELLIGENCE.registryName(), (player, func, modifier) -> {
            // for every modifier applied/removed to INTELLIGENCE, the same modifier is applied/removed for MANA as well,
            Util.apply(func, player, MyMod.MANA, modifier, 0.1D);
        });
    });
}
```

Above shows `Util#apply` but without a limit parameter; this is useful for if you want your attribute to keep flat addition/subtraction but use different values to the amount added/subtracted.