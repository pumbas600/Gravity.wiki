# Why Do I Need This?

Sometimes it is useful when dealing with numbers, to know the unit that is associated with it. This solar system simulator is a good example of when something like this becomes necessary. In a situation like this, where meaningful units are imperative to understand what is happening and for implementing calculations a Unity unit can be found lacking. The issue with not associating values to a specific unit and instead to a Unity unit is that not only do you have to be conscious when programming what Unit you're actually dealing with, but it also makes any resulting values, such as a celestial body's velocity, which normally would in Unity units are simply meaningless when trying to understand how they relate to what we see in real life.

By instead using `MultiUnitObject<T>`, you don't need to worry about if you're dealing with the same Units, as this is done internally for you. Simultaneously, the resulting values are now meaningful:

ASSIGN STATIC UNITYUNIT unit.

`MultiUnitObject<T>` makes this particularly easy to do, while still keeping all the operations available to numbers. To get started, you will need to extend the abstract `MultiUnitObject<T>` class.

# Extending MultiUnitObject\<T>

For this example let's create the `UnitFloat` class, a unit wrapper for floats.

It is important to mention, that any class that extends `MultiUnitObject<T>` should have the `[System.Serializable]` attribute if you wish for it to be able to be used in the Unity Inspector.

## Constructors

There are 3 constructors that will need to be implemented when extending `MultiUnitObject<T>`. Fortunately, all you need to do is make this call the base constructor and so unless you wish to pass in more parameters, it will always be the same regardless of the type of T. 

```C#
[System.Serializable]
public class UnitFloat : MultiUnitObject<float>
{
    public UnitFloat(MultiUnitObject<float> other) : base(other)
    {
    }

    public UnitFloat(float value, bool overrideCheckUnits = false, params Unit[] units) : base(value, overrideCheckUnits, units)
    {
    }

    public UnitFloat(float value, params Unit[] units) : base(value, units)
    {
    }
...
```

## Overriding Methods

There are also 3 methods you will need to override. These being `DeepCopy()`, `ConvertValue(float value, Unit unit)` and `GetAsNew(params Unit[] units)`.

Overriding DeepCopy and GetAsNew is easily done, as this functionality is always the same and is all implemented in the `MultiUnitObject<T>`:

```C#
protected override MultiUnitObject<float> DeepCopy()
{
    return new UnitFloat(this); 
}    

public new UnitFloat GetAsNew(params Unit[] units)
{
    return (UnitFloat)base.GetAsNew(units);
}
```
The DeepCopy method is only necessary as `MultiUnitObject<T>` is an abstract class and so it cannot create instances of itself.

The GetAsNew method is simply needed to cast it to `UnitFloat`, so that you don't have to do this every time you call the function. This is important as the operators which are implemented later won't work if it's a `MultiUnitObject<float>`.

The ConvertValue method defines the basis of converting values of different types. It takes two parameters, `float value` its current value and `Unit unit`, the new unit it is to be converted to. The current unit can be found using `Unit currentUnit = Units[unit.UnitType]`. To aid in the conversion of units, the `UnitHelper` class, has a method `ConvertFloat(float value, Unit from, Unit to)`. This makes implementing the ConvertValue class for any float-based classes, such as Vector3 very easy.

```C#
//UnitHelper class:

public static float ConvertFloat(float value, Unit from, Unit to)
{
    //NOTE: Its important to use the power of the from unit, as when converting to another unit, its power may not necessarily be the same
    //      (This simply makes it easier to convert and reduces the number of copies of Units needed to be made).
        
    return value * Mathf.Pow(from.Multiplier / to.Multiplier, from.Power);
}

//UnitFloat class:

protected override float ConvertValue(float value, Unit unit)
{
    return UnitHelper.ConvertFloat(value, Units[unit.UnitType], unit);
}
```

## Implementing Operators

This is unfortunately still a very manual and generally painful process, however, `MultiUnitObject<T>` does implement some static helper function to try and make this easier. There are many operations that can be defined, however, we'll only cover the basic operations between `UnitFloats`, although, helper functions exist for between `floats` and instances of `MultiUnitObject<T>` too. 

These helper functions all have the same underlying parameters, for example, the `MultUnitObjs` helper method takes 3 parameters: `MultiUnitObject<T> left, MultiUnitObject<K> right, Func<MultiUnitObject<T>, MultiUnitObject<K>, T> multiplier`. Note the usage of two different types, T and K. This means you can use this helper function for a multiplication operation between two different instances of `MultiUnitObject<T>` if you wish, as the underlying functionality behind the scenes is independent of this.

The most important parameter is the multiplier `Func`. This is used to define how the two objects actually multiply together. It takes two parameters, the left and right parameter respectively and must return the multiplication of them as a type `T`. 

**NOTE:** You do not need to consider their units, it is literally just the multiplication of their values, as their units are converted in the helper function already.

Defining the multiplication between two `UnitFloats` can then be done simply using this function:

```C#
public static UnitFloat operator *(UnitFloat left, UnitFloat right) => (UnitFloat)MultUnitObjs(left, right, (l, r) => l.value * r.value)
```

**NOTE:** It is important to cast the result back to a `UnitFloat` after each operation.

Similiar helper functions exist for Addition, Subtraction, Division and Comparisons:

```C#
public static UnitFloat operator /(UnitFloat left, UnitFloat right) => (UnitFloat)DivUnitObjs(left, right, (l, r) => l.value / r.value);

public static UnitFloat operator +(UnitFloat left, UnitFloat right) => (UnitFloat)AddUnitObjs(left, right, (l, r) => l.value + r.value);

public static UnitFloat operator -(UnitFloat left, UnitFloat right) => (UnitFloat)SubUnitObjs(left, right, (l, r) => l.value - r.value);

public static bool operator >(UnitFloat left, UnitFloat right) => ComparisonUnitObjs(left, right, (l, r) => l > r);

public static bool operator <(UnitFloat left, UnitFloat right) => ComparisonUnitObjs(left, right, (l, r) => l < r);
 
 ...
```

## Creating a Unity Drawer

Unfortunately, Unity doesn't support generic property drawers at this stage, this means to make your MultiUnitObject class show up in the inspector correctly, some slight boiler code is required. Once again, this has been almost entirely done in an abstract class.

To create a property drawer for the `UnitFloat` class, all you to do is extend the `MultiUnitDrawer<T>` class as shown below:

```C#
[UnityEditor.CustomPropertyDrawer(typeof(UnitFloat))]
public class MultiUnitFloatDrawer : MultiUnitDrawer<float> { }
```

And just with that, our UnitFloat now correctly shows in the inspector.

# Creating Instances

After you have created a class that extends `MultiUnitObject<T>` you can then create instances of it. In almost all situations, this should be done with the `UnitFloat(float value, params Unit[] units)` constructor. 

For example, a velocity `UnitFloat` can be created very simply:

```C#
UnitFloat velocity = new UnitFloat(10F, Unit.Metre, Unit.Second^-1); //10ms-1
```

# Usage

MultiUnitObjects have several useful functions:

```C#
UnitFloat volume = new UnitFloat(1F, Unit.Metre^3);

//Conversion methods:

//Note: Whenever you're converting, it doesn't matter the power of the units passed in, as you cannot convert m3 to cm2, so it is assumed that the power is the same.
float volumeFloatInCm3 = volume.GetAs(Unit.Centimetre); //1000000F

UnitFloat volumeCm3 = volume.GetAsNew(Unit.Centimetre); //Returns a deep copy of volume in cm3.

volume.ChangeTo(Unit.Centimetre); //Changes the volume to be in cm3.

//Other useful methods:

Unit[] units = volume.GetUnits(); //returns an array containing the unit: Unit.Centimetre^3.
volume.ToString() //1000000 cm3
volume.GetUnitString() //cm3.

//Checks if you can convert to that unit. This requires that the UnitFloat already contains a unit of the same //UnitType. Note: This will also return false if it is currently that unit.
volume.IsValidUnit(Unit.Second); //false
```

MultiUnitsObjects also contain a few niche utility functions, that will rarely be used:

```C#
UnitFloat velocity = new UnitFloat(1, Unit.Metre, Unit.Second^-1);

//For some reason, let's say you want to multiply the value of velocity directly, rather than through //the MultiUnitObject<T> operation helper methods:
float time = 2F;
velocity.value *= time;

//You can then manually update the units of velocity using the UpdateUnits method.
//This works by adding the powers of units with the same UnitType together.

velocity.UpdateUnits(Unit.Second);
velocity.ToString(); //2m - Seconds cancelled and so was removed.

```

If for some reason, you were in a situation and needed to manually invert a `MultiUnitObject<T>` unit's, this can be simply done by calling the `InvertUnits()` method, which multiplies each unit's power by -1 and then returns the newly inverted units.

## Config

`MultiUnitObject<T>` currently has some static config you are able to adjust:

- **CheckForSameUnitWhenAdding** (`boolean`): _By default this is true. This will check that two MultiUnitObjects have the same units before adding, and will raise a warning if they don't. In some situations, where performance is imperative, this can be disabled if you know they have the same units._

# OverrideCheckUnits

This is a boolean you may have noticed that you can pass into the constructor for a `MultiUnitObject<T>`. This is primarily used internally by the class as you cannot directly save what unit you have changed to in the inspector as it is stored in a Dictionary. Instead, its symbol is instead saved in a list of strings. This list of strings is checked internally, and if it doesn't match up with the units it currently has, then it knows it's been changed in the inspector and so it updates it. This is where the `overrideCheckUnits` boolean comes into play; by setting it to true, you can disable this, which will improve performance slightly. This is automatically overridden in all future copies of a `MultiUnitObject<T>`, whenever an operation is applied to it, or a copy of it is made as these copies are guaranteed to not be modifiable in the inspector.