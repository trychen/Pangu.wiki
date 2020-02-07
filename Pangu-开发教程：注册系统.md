在 Pangu 中，提供了一系列的注解，可以快速注册方块、物品等元素。

Simple：
```java
public class Items {
    @RegItem
    public static Item item1 = new Item();

    @RegItem
    public Item item2 = new Item(); //无法注册
}
```

通过上述代码，我们就可以快速注册一个物品。但是为什么是一个？因为在注册时，对于静态的元素，可以直接获取到对象，所以可以成功注册 `item1` 。**但对于非静态的元素，将会从 InstanceHolder 获取类的实例。**但我们并未将实例注入 `InstanceHolder` ，所以注册器无法获取到对象，将无法注册。我们只需要给类添加 `@AutoWired` 注解即可自动注入到 `InstanceHolder` 中。之后 item2 便可注册成功。

## 注册名
我们都知道对于大部分内容，Forge 都用 RegistryName 来标记。在注册元素前我们要先 `setRegistryName`  才能让元素注册。当然，你也可以选择手动传入名称。但是在 Pangu Core 中，我们提供了一个通过字段生成 RegistryName 的工具类 NameBuilder 来通过变量名称来生成 RegistryName。同时几乎所以内建的注册器（@RegBlock、@RegItem、…）都支持，**只要我们规范命名变量即可，无需手动往注解中传入名称**。比如：

```java
@RegItem
Item hugeSword = new PGSword(...);
```

我们没有手动将名称传入注解 `@RegItem` 中，所以注册器会自动从变量名（hugeSword）中生成。通过 `NameBuilder#apart(String)`，`hugeSword` 将会自动转换为`["huge", "sword"]`。并构建 RegistryName 传入 `Item#setRegistryName(String)` 中。

那么什么是规范的命名呢？NameBuilder 支持大驼峰、小驼峰、常量命名，如下形式都是被支持的：

* HelloWorld
* helloWorld
* HELLO_WORLD

## 内置的注册器
Pangu Core 默认提供了相当一部分的注册器，列表如下：

* **RegItem** 用于注册物品，只能用于 Item 字段
* **RegBlock** 用于注册方块，只能用于 Block 字段
* **RegEntity** 用于注册实体，只能用于 EntityEntry
* **RegPotion** 用于注册药水，只能用于 Potion 字段
* **RegRecipe** 用于注册合成表，只能用于 IRecipe 字段/类 或 IRecipeProvider 对象
* **RegSound** 用于注册声音，只能用于 SoundEvent 字段
* **RegTileEntity** 用于注册 TileEntity，只能用于继承 TileEntity 的类

## 共享的 CreativeTabs
Pangu 提供一个注解 `@SharedCreativeTab` 用于不同子模组间使用共享的 CreativeTabs。

Simple：
```java
@AutoWired
@SharedCreativeTab("tools")
public class Tools {
    @RegItem("swords")
    public Item swords = new PGItem().setUnlocalizedName("swords");
}
```

上述代码中，我们对类使用了注解 `@SharedCreativeTab` ，类中的所有的物品和方块都将自动设置为一个共享的 CreativeTabs。当然你也可以将你也可以 `@SharedCreativeTab`注解到变量中，将可以设置单个物品的 CreativeTabs，例如：

```java
@RegItem("swords")
@SharedCreativeTab("tools")
public Item swords = new PGItem().setUnlocalizedName("swords");
```

使用 CreativeTabRegister 中的 getTab(String key) 方法直接获取到实例。

## 自定义注册器
Pangu 使用了非常灵活的方式实现了注册器，开发者可以快速实现自己的注解注册器。一个简单的注册器，只需要实现 IRegister 接口，并且在注解上使用 `@RegisteringHandler(CustomRegister.class)`。

示例:

RegInfo.java
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
@RegisteringHandler(CustomRegister.class)
public @interface RegInfo {
}
```

CustomRegister.java
```java
@AutoWired
public class CustomRegister implements IRegister<RegInfo, String> {
    @Override
    public void registerField(Field field, String instance, RegInfo annotation, String domain) {
        System.out.println(instance);
    }
}
```

以上代码简单实现了一个注解注册器，运行时将会将输出被注解的 String 变量的内容。

## 注册器如何获取到你的 MODID？

Pangu Utils 中有一个叫做 ModFinder 的工具类，该工具类可以通过 Class 所属的包名或者 Source 获取到对应的 Mod。但是对于出现特殊的情况时，会通过包路径来判断所属的 Mod，所以我们应该避免包路径冲突！