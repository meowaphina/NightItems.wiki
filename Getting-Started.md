# Getting Started

First see [maven/gradle](https://github.com/Wyvii/NightItems/wiki/Using-Maven-Gradle)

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
AbstractActionComponent,