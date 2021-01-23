# Accessing An Attribute

The PlayerEx API exposes attributes to the Forge capability system, allowing for simpler use. The API introduces a new capability via the `com.github.clevernucleus.playerex.api.attribute.IPlayerAttributes` interface, which is accessed with `com.github.clevernucleus.playerex.api.ExAPI#playerAttributes`. See the following:

```
ExAPI.playerAttributes(player).ifPresent(cap -> {
    // access to the IPlayerAttributes capability
});
```

The capability includes five useful methods:

- `IPlayerAttributes#get`
- `IPlayerAttributes#add`
- `IPlayerAttributes#forceSet`
- `IPlayerAttributes#applyModifier`
- `IPlayerAttributes#removeModifier`

The following show how to use these by continuing our mana example:

```
ExAPI.playerAttributes(player).ifPresent(cap -> {
    // gets the current mana value from the player
    double mana = cap.get(player, MyMod.MANA);
});
```
```
ExAPI.playerAttributes(player).ifPresent(cap -> {
    // adds 5 mana
    cap.add(player, MyMod.MANA, 5D);
    // subtracts 5 mana
    cap.add(player, MyMod.MANA, -5D);
});
```
```
ExAPI.playerAttributes(player).ifPresent(cap -> {
    // sets the mana value to 5
    // note that this does not trigger adder/modifier functions -> so no follow up attributes
    cap.forceSet(player, MyMod.MANA, 5D);
});
```
```
// UUIDs should always be declared using static final so that they only need to be initialised once
static final UUID uuid = UUID.fromString("fbfd94f3-9533-46ce-9221-86cfe1fa9732");
static final AttributeModifier modifier = new AttributeModifier(uuid, "bonus_mana", 5D, AttributeModifier.Operation.ADDITION);

ExAPI.playerAttributes(player).ifPresent(cap -> {
    // applies a modifier that adds 5 mana
    cap.applyModifier(player, MyMod.MANA, modifier);
});
```
```
// UUIDs should always be declared using static final so that they only need to be initialised once
static final UUID uuid = UUID.fromString("fbfd94f3-9533-46ce-9221-86cfe1fa9732");
static final AttributeModifier modifier = new AttributeModifier(uuid, "bonus_mana", 5D, AttributeModifier.Operation.ADDITION);

ExAPI.playerAttributes(player).ifPresent(cap -> {
    // removes a modifier that adds 5 mana
    cap.removeModifier(player, MyMod.MANA, modifier);
});
```

An example of a maximum health addition modifier being applied is shown below:
```
// UUIDs should always be declared using static final so that they only need to be initialised once
static final UUID uuid = UUID.fromString("7b160b70-319a-4f76-ad34-71569e275a96");
static final AttributeModifier modifier = new AttributeModifier(uuid, "bonus_health", 5D, AttributeModifier.Operation.ADDITION);

ExAPI.playerAttributes(player).ifPresent(cap -> {
    // Applies a modifier that adds 5 maximum health
    cap.applyModifier(player, PlayerAttributes.MAX_HEALTH, modifier);
});
```

Note that attribute modifiers remain applied until removed; applying the same modifier to the same attribute multiple times does nothing - the same attribute modifier (*based on UUID*) can only be applied to the same attribute *once*, however the same attribute modifier can be applied to multiple different attributes.