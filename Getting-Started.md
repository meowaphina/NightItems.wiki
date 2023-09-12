# Getting Started

First see [maven/gradle](https://github.com/Wyvii/NightItems/wiki/Using-Maven-Gradle)

# THIS IS UNFINISHED IF YOU WANT TO SEE SOME EXAMPLES HERE [EXAMPLES](https://github.com/Wyvii/NightItems/wiki/Examples)

## Basic Item System

The framework has a base implementation of items, however its suggested you make your own implementation.

To do this requires a few basic steps:

1. Creating your AbstractNightItem (Basically the base item class) implementation
2. Creating some components for your system, these will be used to generate the item
3. **[OPTIONALLY]** Creating your own Item Factory & Registry
4. Building the Items

# Creating an AbscractNightItem implementation

The AbstractNightItem class has a few base constructors but for our purposes we will use the default one

To create your base item class you will need to

```java
public abstract class MyItemBase extends AbstractNightItem {
    public MyItemBase(String name, Material material, boolean glowing, boolean unique, List<ItemComponent> components) { // change these params to be relevant to your item system, this is just an example, it isn't meant to stay like this.
        super(name, material, glowing, unique, components); // call the base method

        setupDrawables()
    }
}
```

## [Optionally] you can implement the #draw method to customize the text that gets displayed on the items name
```java
@Override
public String draw(String input) {
    return getName(); // default just returns the items name but if you had something like a rarity you could do the rarities color + getName() to customize it
}
```

Ok now that we have our item base we can move on to step 2

# Creating Components

Creating components is trivial and a simple task, there are a few simple components built in you can implement e.g.
The base of all of them which is
## Base Components
ItemComponent

and...
AbstractActionComponent,
DescribableComponent,
DrawableComponent,
TreeComponent<T>,
AbstractItemStat<T>

## Creating Components

but lets say we want a custom component that can contain an items rarity, category and type, and a second component which can hold the description for the item,

### Description Component
We can create the description component by defining a new class that implements DescribableComponent

```java
public class DescriptionComponent implements DescribableComponent
```

We can then define the description field
```java
private String[] description;
```

then the constructor

```java
public DescriptionComponent(String... description) {
    this.description = description;
}
```

then implement the #description method
```java
@Override
public String[] description() {
    return description;
}
```

as well as the component's name
```java
@Override
public String getName() {
    return "Description Component";
}
```

#### Serializable Components
**[OPTIONALLY]** if you want to serialize this I suggest adding a constructor that takes in an NBTCompound from the NBTAPI

```java
public DescriptionComponent(NBTCompound input) {
    deserialize(input);
}
```

then you have to implement the serialize and deserialize method

```java
@Override
public NBTCompound serialize(NBTCompound input) {
    input.setString("description", String.join(";", description));
    return input;
}

@Override
public void deserialize(NBTCompound input) {
    description = input.getString("description").split(";");
}
```


