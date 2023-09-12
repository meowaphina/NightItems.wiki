Abstract Item Implementation
```java
public abstract class HypixelItem extends AbstractNightItem {
    public HypixelItem(String name, Material material, boolean glowing, boolean unique, List<ItemStat<?>> stats, ItemCategory category, ItemType type, Rarity rarity, List<ActionComponent> actions, String... description) {
        super(name, material, glowing, unique, of(stats, category, type, rarity, actions, description));

        setupDrawables();
    }

    @Override
    public String draw(String input) {
        return getRarity().getColor() + getName();
    }

    public Rarity getRarity() {
        return getComponent(InfoComponent.class).findFirst().get().getRarity();
    }

    public ItemType getType() {
        return getComponent(InfoComponent.class).findFirst().get().getType();
    }

    public ItemCategory getCategory() {
        return getComponent(InfoComponent.class).findFirst().get().getCategory();
    }

    public <T> ItemStat<T> getItemStat(String id) {
        return (ItemStat<T>) getComponent(id).findFirst().get();
    }

    public static List<ItemComponent> of(List<ItemStat<?>> stats, ItemCategory category, ItemType type, Rarity rarity, List<ActionComponent> actions, String... description) {
        List<ItemComponent> components = new ArrayList<>(stats);

        components.add(new DescriptionComponent(description));
        components.addAll(actions);
        components.add(new InfoComponent(rarity, category, type));

        return components;
    }
}
```

Item Rarity, Category, Type
```java
@Getter
public enum Rarity {
    BASIC("Basic", "#5c5c5c", 0),
    COMMON("Common",  "#ffffff", 1),
    UNCOMMON("Uncommon", "#4efc74", 2),
    RARE("Rare", "#5685fc", 3),
    EPIC("Epic", "#944dff", 4),
    LEGENDARY("Legendary", "#f7bd3e", 5),
    MYTHIC("Mythic", "#cf63f2", 6),
    ULTIMATE("Ultimate", "#5cffa3", 7),

    ADMIN("Admin", "#eb504d", 1000),


    ;

    private final String name;
    private final String color;
    private final int id;

    Rarity(String name, String color, int id) {
        this.name = name;
        this.color = "&" + color;
        this.id = id;
    }

    public static String[] getNames() {
        String[] names = new String[Rarity.values().length];
        for (int i = 0; i < names.length; i++) {
            names[i] = Rarity.values()[i].name();
        }
        return names;
    }
}
```

```java
@Getter
public enum ItemCategory {
    NONE("None", "#ffffff", 0),
    ;

    private final String name;
    private final String color;

    private final int id;

    ItemCategory(String name, String color, int id) {
        this.name = name;
        this.color = "&" + color;
        this.id = id;
    }

    public static String[] getNames() {
        String[] names = new String[ItemCategory.values().length];
        for (int i = 0; i < names.length; i++) {
            names[i] = ItemCategory.values()[i].name();
        }
        return names;
    }

}
```

```java
@Getter
public enum ItemType {
    PICKAXE("Pickaxe", "#76d4e3", 0),
    AXE("Axe", "#f72840", 1),
    SHOVEL("Shovel", "#67ff38", 2),
    HOE("Hoe", "#ed882f", 3),
    SWORD("Sword", "#65daf7", 4),
    BOW("Bow", "#f78565", 5),
    ARMOR("Armor", "#981df0", 6),
    BLOCK("Block", "#ff5eda", 7),
    MISC("Misc", "#5c5c5c", 8),
    ;

    private final String name;
    private final String color;

    private final int id;

    ItemType(String name, String color, int id) {
        this.name = name;
        this.color = "&" + color;
        this.id = id;
    }

    public static String[] getNames() {
        String[] names = new String[ItemType.values().length];
        for (int i = 0; i < names.length; i++) {
            names[i] = ItemType.values()[i].name();
        }
        return names;
    }

}```