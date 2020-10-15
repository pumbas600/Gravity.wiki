# Construction

You can create a unit very simply by creating an instance of `Unit`. It is important to mention that the unit's class already defines several static Unit shorthand getters.

The `Unit` constructor takes the following 4 parameters:

* **UnitSymbol** (`string`): _The symbol for the unit._
* **Multiplier** (`float`): _How many of the base unit is needed for one of this unit. **E.g:** A km would have a multiplier of 1000F, as 1000m are in 1km._
* **UnitType** (`UnitType`): _The type of unit this is. Currently, this is limited to one of the following: `LengthUnit`,`MassUnit`,`DurationUnit`. Only units of the same `UnitType` can be converted between._
* **Power** (`float`): _An optional parameter that describes the power of the unit. By default, this is 1._

**E.G:**
```C#
Unit Metre = new Unit("m", 1F, UnitType.LengthUnit);
Unit Kilometre = new Unit("km", 1000F, UnitType.LengthUnit);
```

# Methods

```C#
Unit Metre = new Unit("m", 1F, UnitType.LengthUnit);
Unit Second = new Unit("s", 1F, UnitType.DurationUnit);

Metre.ToString(); //"m" - The power is not added to the string ONLY if its 1.
Second.ToString(); //"s-1"

Unit metreCopy = Metre.DeepCopy(); //Creates a deepcopy of the unit.
```

# Operations

The unit class overrides only a single operator, that being `^`. This is not used for its usual bit-wise operations, but instead creates a deep copy of the unit and sets the power to the float on the right of the `^`.

This is intended for the following usage:

```C#
public class UnitClass {
  public static Unit Metre = new Unit("m", 1F, UnitType.LengthUnit);
}

...

Unit Volume = UnitClass.Metre^3 //Creates a deep copy of the metre unit and set its power to 3.
```

# Unity Inspector.

You are able to convert between units of the same `UnitType` in the unity inspector due to a custom drawer for `MultiUnitObject<T>`. For your units to appear as an option to convert to in the inspector, they must be in a class with the `[UnitContainer]` attribute. The inspector then scans the Assembly for classes with this attribute and then gets all **static** `Unit` fields and properties. This enables you to create new units that are automatically registered by the drawer.
