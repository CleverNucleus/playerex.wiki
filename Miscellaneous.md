# Miscellaneous

This goes over minor things and other methods, as well as the API structure.

### `Util`

- `#dim`
> - inputs: `double`, `double`, `double`; return: `double`
> - Takes in numberA, numberB, limit, and returns the added/subtracted value with diminishing returns.
- `#add`
> - inputs: `IPlayerAttributes`, `PlayerEntity`, `IPlayerAttribute`, `double`, `double`
> - Can be used instead of `IPlayerAttributes#add`. Takes in capability, player, attribute, amount, limit, and adds/subtracts the input amount to the current value of the input attribute with diminishing returns.
- `#apply`
> - inputs: `TriFunction<...>`, `PlayerEntity`, `IPlayerAttribute`, `AttributeModifier`, `double`, `double`
> - Only to be used in modifier functions, purely a helper methods. Takes in a trifunction, player, attribute, attribute modifier, multiplier, limit, and applies/removes the input modifier to the input attribute, whilst changing the value of the modifier to align with diminishing returns calculations, and multiplies the value by the input multiplier.
- `#apply`
> - inputs: `TriFunction<...>`, `PlayerEntity`, `IPlayerAttribute`, `AttributeModifier`, `double`
> - Only to be used in modifier functions, purely a helper methods. Takes in a trifunction, player, attribute, attribute modifier, multiplier, and applies/removes the input modifier to the input attribute, whilst multiplying the value of the modifier by the input multiplier, to allow for magnitude differences in input and output.

### `IPlayerAttributes`

- `#expCoeff`
> - inputs: `PlayerEntity`; return: `double`
> - Gets a multiplier from 0 - 1 that is used to determine how much experience is needed to level up.
- `#get`
> - inputs: `PlayerEntity`, `IPlayerAttribute`; return: `double`
> - Gets the input attribute's current (total) value for the input player (this includes active modifiers).
- `#add`
> - inputs: `PlayerEntity`, `IPlayerAttribute`, `double`
> - Adds the input value to the input attribute's current value for the input player (this triggers follow up adder functions).
- `#forceSet`
> - inputs: `PlayerEntity`, `IPlayerAttribute`, `double`
> - Sets the input attribute's value to the input value (does **not** trigger adder functions).
- `#applyModifier`
> - inputs: `PlayerEntity`, `IPlayerAttribute`, `AttributeModifier`; return: `IPlayerAttributes`
> - Applies the input attribute modifier to the input attribute for the input player. All inputs can be null and this still returns a valid non-null `IPlayerAttributes` capability instance (useful for chaining). This modifier remains active until `IPlayerAttributes#removeModifier` is called for the same input attribute and the same input attribute modifier.
- `#removeModifier`
> - inputs: `PlayerEntity`, `IPlayerAttribute`, `AttributeModifier`; return: `IPlayerAttributes`
> - Removes the input attribute modifier from the input attribute for the input player. All inputs can be null and this still returns a valid non-null `IPlayerAttributes` capability instance (useful for chaining). This method does nothing if the input attribute modifier is not applied to the input attribute.

- `#write`
> - return: `CompoundNBT`
> - Gets a mutable instance of the capabilities compound tag. Use of this is discouraged as a mistake handling this tag would cause serious issues, but if needed this can be used to write custom data to the capability.
- `#read`
- input: `CompoundNBT`
> - Sets the capabilities compound tag to the input. Should not be used unless the input is `IPlayerAttributes#write`.

### API Structure

    com.github.clevernucleus.playerex.api
        ├attribute
        |   ├IPlayerAttribute
        |   ├IPlayerAttributes
        |   ├PlayerAttribute
        |   └PlayerAttributes
        ├client
        |   ├ClientReg
        |   └Page
        ├ExAPI
        ├Limit
        ├TriFunction
        └Util

