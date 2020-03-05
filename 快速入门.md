
> 简单来说，盘古是一个 Minecraft Forge 开发工具库。本是 1.12.2 版本的 华夏文明（ChinaCraft），由于某些原因，最终成为了一个快速开发框架。

## 主要功能
* **UI 框架**：一个基于 GuiScreen 的 UI 框架，拥有更加完善的组件系统
* **Bridge 通讯**：允许开发者直接调用方法即可完成服务端、客户端之间的相互通信，不需要再手动发包。
* **Loader 系统**：盘古提供了不少了注解，可以用于快速注入
* **Registering System 内容注册器**：可以通过注解快速注册物品、方块等
* **Custom Font Renderer 字体**：允许开发者加载自定义的字体
* **Utils 工具类**：盘古提供了不少的工具类，覆盖数据、渲染等方面

## 在项目中配置 Pangu

> Pangu 使用了 Jitpack 作为远程 Maven 仓库。如网络等有问题，可直接在 Github Releases 页面下载，并引入依赖
> 
> **相关链接：**[项目 GitHub 地址](https://github.com/MinecraftPangu/Pangu)、[示例项目地址](https://github.com/MinecraftPangu/Pangu-Example)


### 创建基于 Pangu 的新项目
你可以直接下载我们的 [示例项目](https://github.com/MinecraftPangu/Pangu-Example)（[一键下载链接](https://github.com/MinecraftPangu/Pangu-Example/archive/master.zip)），下载好后，修改相关配置。

使用终端执行以下命令（IDEA用户）：`gradle setupDecompWorkspace idea gIR`。

然后直接使用 IDEA 打开该文件夹即可。

### 在已有项目中引入 Pangu
你只需要在 `build.gradle` 文件中，加入以下内容即可，**注意更换为最新的版本号！**
```groovy
repositories {
    maven { url 'https://www.jitpack.io' }
}

dependencies {
    implementation "com.github.MinecraftPangu:Pangu:1.13.7:dev"
}

// IDE Runner Settings from https://blog.ustc-zzzz.net/add-jvm-arguments-to-ide-in-forge-mod-projects/
// 以下部分代码是为了在开发环境中引入 Pangu 的 CoreMod
ext.jvmArguments = [
        '-Dfml.coreMods.load=cn.mccraft.pangu.core.asm.PanguPlugin'
]

makeEclipseCleanRunClient.doFirst {
    def jvmArg = String.join(' ', jvmArguments)
    it.setJvmArguments(jvmArg)
}

makeEclipseCleanRunServer.doFirst {
    def jvmArg = String.join(' ', jvmArguments)
    it.setJvmArguments(jvmArg)
}

idea.workspace.iws.withXml {
    def runManager = it.asNode().component.find({ it.@name == 'RunManager' })
    runManager.configuration.findAll({ it.@type == 'Application' }).each {
        def mainClass = it.option.find({ it.@name == 'MAIN_CLASS_NAME' }).@value
        if (mainClass == 'GradleStart' || mainClass == 'GradleStartServer') {
            def jvmArg = String.join(' ', jvmArguments)
            it.option.find({ it.@name == 'VM_PARAMETERS' }).@value = jvmArg
        }
    }
}
```

## Pangu 中常用组件的快速入门

### @Load
在使用了盘古后，我们不在需要通过 `CommonProxy` 的方法来执行初始化操作：

```java
public interface ExampleMessage {
    @Load
    static void init() {
        PanguExample.getLogger().info("Pangu-Example initialization");
    }
}
```

我们可以在任意可见静态方法上加上 `@Load` 注解，当游戏在进行预初始化（Pre-Initialization）时，该方法则会被执行。

如果你的初始化操作，仅在客户端执行，则可以通过修改 `@Load` 注解中的属性控制。**（在服务端启动时，将会删除该方法，将同时有 @SideOnly 的效果）**

```java
@Load(side = Side.CLIENT)
static void init() {
    PanguExample.getLogger().info("Pangu-Example initialization (client-side)");
}
```

当然还有其他的属性，请自行查询。

### @BindKeyPress
该注解提供了快速绑定按钮到按键的功能。

```java
@BindKeyPress(Keyboard.KEY_O)
static void keyDown() {
    PanguExample.getLogger().info("YOU PRESSED O!");
}
```

你可以将该功能用于调试（建议添加 `devOnly = true`，表示仅在开发环境中生效），也可以用作你 Mod 中某功能的触发按键（建议加入 `description = "key.xxxx"`，则该案件将会对应注册按键绑定，用户可以在设置界面中修改）

### @Reg 注册器
盘古 `cn.mccraft.pangu.core.loader.annotation` 包下提供了一些游戏相关内容的注册注解，只需要将对应内容注解即可自动完成注册。

```java
public class Items {
    // 自动注册为 modid:simple_item
    @RegItem
    public static Item simpleItem = new Item();
}
```

### @Bridge
Bridge 是一个快速通信框架，允许开发者“远程调用方法”。

```java
@BindKeyPress(value = Keyboard.KEY_O, devOnly = true)
static void keyDown() {
    say("I'm Chen");
}

@Bridge
static void say(String message) {
    PanguExample.getLogger().info("Message From client: " + message);
}
```

当我们在客户端调用 say 方法时，将会被重定向服务端中执行该方法。特殊的你可以在方法中添加`EntityPlayer`参数，将会自动设置为发送者。

```java
@BindKeyPress(value = Keyboard.KEY_O, devOnly = true)
static void keyDown() {
    say(null, "I'm Chen");
}

@Bridge
static void say(EntityPlayer player, String message) {
    PanguExample.getLogger().info("Message From " + player.getName() + ": " + message);
}
```

### UI 系统
新的界面系统是盘古的核心功能之一，内容众多在此不做介绍。使用 Pangu UI 的例子：

![Clay](http://yanxuan.nosdn.127.net/126f3191d874f1e7359f4f3925e15647.png)

截图来自`网易方块帝国服务器`

## 总结
以上内容是盘古中比较基础而且比较快上手的内容，主要是给大家一个大概的使用示例。

***当前盘古仍然处于测试版本，有任何问题可以在下面回复留言，会尽量回复。***