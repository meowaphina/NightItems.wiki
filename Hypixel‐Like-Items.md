# Basic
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

}
```

# Components
```java
@Getter
@Setter
public class InfoComponent implements DrawableComponent {
    private Rarity rarity;
    private ItemCategory category;
    private ItemType type;

    public InfoComponent(Rarity rarity, ItemCategory category, ItemType type) {
        this.rarity = rarity;
        this.category = category;
        this.type = type;
    }

    public InfoComponent(NBTCompound input) {
        deserialize(input);
    }

    @Override
    public List<String> draw(List<String> input) {
        input.add(rarity.getColor() + "&l" + rarity.getName() + " &7(" + category.getName() + ") (" + type.getName() + ")");
        return input;
    }

    @Override
    public String getName() {
        return "Info Component";
    }

    @Override
    public NBTCompound serialize(NBTCompound input) {
        input.setString("rarity", rarity.name());
        input.setString("category", category.name());
        input.setString("type", type.name());

        return input;
    }

    @Override
    public void deserialize(NBTCompound input) {
        rarity = Rarity.valueOf(input.getString("rarity"));
        category = ItemCategory.valueOf(input.getString("category"));
        type = ItemType.valueOf(input.getString("type"));
    }
}
```

```java
@Getter
@Setter
public class DescriptionComponent implements DescribableComponent {
    private String[] description;

    public DescriptionComponent(String... description) {
        this.description = description;
    }

    public DescriptionComponent(NBTCompound input) {
        deserialize(input);
    }

    @Override
    public String getName() {
        return "Description Component";
    }

    @Override
    public NBTCompound serialize(NBTCompound input) {
        input.setString("description", String.join(";", description));
        return input;
    }

    @Override
    public void deserialize(NBTCompound input) {
        description = input.getString("description").split(";");
    }

    @Override
    public String[] description() {
        return description;
    }
}
```

## Stat Component
```java
public class SimpleItemStat<T> extends AbstractItemStat<T> {
    private String id;
    public SimpleItemStat(String name, Color color, String operator, OperatorPosition position, String... description) {
        super(name, color, operator, position, description);

        id = name.replace(" ", "_").toUpperCase();
    }
    public SimpleItemStat(T value, String name, Color color, String operator, OperatorPosition position, String... description) {
        super(value, name, color, operator, position, description);

        id = name.replace(" ", "_").toUpperCase();
    }

    public SimpleItemStat(String name, String id, Color color, String operator, OperatorPosition position, String... description) {
        super(name, color, operator, position, description);

        this.id = id;
    }

    public SimpleItemStat(T value, String name, String id, Color color, String operator, OperatorPosition position, String... description) {
        super(value, name, color, operator, position, description);

        this.id = id;
    }

    @Override
    public NBTCompound serialize(NBTCompound input) {
        NBTCompound compound = input.getOrCreateCompound("stats");
        NBTCompound stat = compound.getOrCreateCompound(getId());

        stat.setString("name", getName());
        stat.setString("id", getId());
        stat.setObject("value", get());
        stat.setString("color", getColor().getHex("#"));
        stat.setString("operator", getOperator());
        stat.setString("position", getPosition().name());
        StringBuilder builder = new StringBuilder();

        for (String s : getDescription()) {
            builder.append(s).append(";");
        }

        stat.setString("description", builder.toString());


        return input;
    }

    @Override
    public void deserialize(NBTCompound input) { }

    @SuppressWarnings("unchecked")
    public static <T> SimpleItemStat<T> load(String id, NBTCompound input) {
        NBTCompound stat = input;

        String name = stat.getString("name");
        T value = (T) stat.getObject("value", Object.class);
        Color color = Color.fromHex(stat.getString("color"));
        String operator = stat.getString("operator");
        OperatorPosition position = OperatorPosition.valueOf(stat.getString("position"));
        String[] description = stat.getString("description").split(";");

        return new SimpleItemStat<>(value, name, id, color, operator, position, description);
    }
}
```

```java
public class DamageStat extends SimpleItemStat<Double> {
    public DamageStat(double value) {
        super(value, "Damage", new Color("#ed5858"), "+", OperatorPosition.START, "This is the damage stat.");
    }
}
```

# EXAMPLE

```java
public class ExampleItem extends HypixelItem {

    public ExampleItem() {
        super("Example Item", Material.STONE, true, true, List.of(new DamageStat(69_420)),
                ItemCategory.NONE, ItemType.BLOCK, Rarity.ADMIN, List.of(new ExampleAction()),"This is an example item.");

        setupDrawables();
    }

    public static class ExampleAction extends AbstractActionComponent {
        public ExampleAction() {
            super("Test", "RIGHT CLICK", 1000L, "This is an example action.");
        }

        @EventHandler
        public void onPlayerRightClick(PlayerInteractEvent e) {
            ItemStack item = e.getPlayer().getInventory().getItemInMainHand();
            if (item.getType() == Material.AIR || item == null) return;

            // you can test for the item here using ItemFactory#validate(ItemStack, String) where String is the ID of the item.

            if (e.getAction() == Action.RIGHT_CLICK_AIR || e.getAction() == Action.RIGHT_CLICK_BLOCK)
                e.getPlayer().sendMessage("You right clicked!");
        }
    }
}
```

# SETUP

```java
private ItemRegistry registry;
private ItemFactory factory;
```

```java
this.registry = new ItemRegistry();
this.factory = new ItemFactory(registry, {PLUGIN});

registry.register(new ExampleItem(), {PLUGIN});
```

# GIVING THE ITEM TO A PLAYER
```java
player.getInventory().addItem(factory.build(new ExampleItem()));
```