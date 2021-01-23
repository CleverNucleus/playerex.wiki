# Adder Functions

One of the major selling points of the PlayerEx attribute system is the ability to have *follow up attributes*. What does that mean? These are best explained using examples:

By default, players gain Skill Points and can spend those Skill Points increasing Constitution, Strength, Dexterity, Intelligence or Luckiness. However, these five attributes all have *follow up attributes*.

- When +1 Constitution is added, +1 Maximum Health and +1% Knockback Resistance are also added.
- When +1 Strength is added, +0.02 /s Health Regen, +0.25 Melee Damage and +0.25D Armour are added.

Etc. for Dexterity, Intelligence and Luckiness. Using the API it is possible to add more attributes that are added to, or to create hooks for every time an attribute is added to - this is a great way to make our MANA attribute more functional. 

For this we will use `PlayerAttributes#registerAdder` - this needs to be called in the `FMLCommonSetupEvent`. Below we will continue our MANA example make it so that for every point in Intelligence added, a point in MANA is added as well:

```
public static void commonSetup(final net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent event) {
    event.enqueueWork(() -> {
        PlayerAttributes.registerAdder(PlayerAttributes.INTELLIGENCE.registryName(), (player, cap, amount) -> {
            // for every amount added to INTELLIGENCE, amount is added to MANA as well
            cap.add(player, MyMod.MANA, amount);
        });
    });
}
```

So, if we get a Skill Point and put a point into Intelligence, we will now also gain a point into MANA. More fancy things can be done here also, for example maybe every five points of MANA gained, the player will spawn a firework or create an explosion. Note that this is all fired solely on the server-side. 

Notice the `IPlayerAttributes#add` method is completely flat/linear. 10 + 10 = 20. Maybe you want diminishing returns when you add mana? Assuming a limit of 100, 10 + 10 would equal 18.99. An added benefit is no matter how much mana is added, it would never reach the limit (100 in this case), only get inifitely close. The use of the API's helper class `com.github.clevernucleus.playerex.api.Util` can be used; below is an example using diminishing returns:

```
public static void commonSetup(final net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent event) {
    event.enqueueWork(() -> {
        PlayerAttributes.registerAdder(PlayerAttributes.INTELLIGENCE.registryName(), (player, cap, amount) -> {
            // for every amount added to INTELLIGENCE, amount is added to MANA with diminishing returns with limit=100
            Util.add(cap, player, MyMod.MANA, amount, 100D);
        });
    });
}
```

Note that we **must** use `FMLCommonSetupEvent#enqueueWork` here, as this is a parallel processing event.

**A word of caution**: devs should take care to avoid recursion here - if an adder is registered to add a point in MANA for every point in INTELLIGENCE, and then another adder is registered to add a point in INTELLIGENCE for every point in MANA, this would likely cause a crash, as one attribute would add to the other, causing the other to add to it, causing it to add to the other etc..