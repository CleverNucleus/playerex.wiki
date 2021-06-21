# Attribute Functions
### Description and Usage
Attribute functions are used to allow you to modify an attribute's value and have that change in value carry over to another attribute. For example, by default when a point is added to Constitution a point is also added to Max Health. Attribute Functions are fully customisable and can be removed/added to any attribute. Attribute functions contain only three pieces of information: the key belonging to the attribute that is being modified (i.e. for the aforementioned example this would be ``minecraft:generic.max_health``); the type of function; and the multiplier.

### attribute
A given attribute can only have one attribute function per attribute - so Constitution couldn't have *two* different attribute functions affecting Max Health, for example. The attribute that gets modified by the attribute function is defined using the **attribute** tag in JSON, and refers to the attribute key. This is usually ``modid:attribute_name``.

### type
An attribute function can be one of two types: ``FLAT`` or ``DIMINISHING``. This value defines *how* the attribute should be modified. Using the previous example, the attribute modifier type is ``FLAT`` by default - this means that when adding a point to Constitution, 1 point is also added to Max Health. The equation for this is:

```
final value = current value + adding value
```

I.e. a "flat" addition. The ``DIMINISHING`` type is more complicated: It defines an addition that has diminishing (i.e. not fully stackable) returns. Following on from the previous example, when a point is added to Constitution, 0.01 points is also added to Knockback Resistance. So lets say we have a current Knockback Resistance of 0.2, and we add 5 points to Constitution; a ``FLAT`` type would mean we end up with 0.25 Knockback Resistance, however because it is ``DIMINISHING``, we end up with ~0.2381 (this assumes that the maximum value for Knockback Resistance is 1.0 - which it is by default). The equation for this is:

```
 // if limit is equal to zero
final value = current value

// if adding value is positive (addition)
final value = limit * ((current value + adding value) / (limit + adding value))

// if adding value is negative (subtraction)
final value = adding value + current value - (current value * adding value / limit)
```

This form of addition results in two primary consequences: firstly, no matter how many points we add to Constitution, Knockback Resistance will never reach it's maximum value - it will only *tend* towards it, and it will require greater and greater numbers to increase it; secondly, this form of addition uses the attribute's maximum value as the limit parameter in the equation - this is why it is important to not just set the maximum value of every attribute to 9999999, since the greater the limit is relative to the amount being added, the more the result will trend closer towards a ``FLAT`` addition. I.e. taking the previous example, if the maximum value for Knockback Resistance was 100, the result would have been ~0.2499 - essentially a ``FLAT`` addition.