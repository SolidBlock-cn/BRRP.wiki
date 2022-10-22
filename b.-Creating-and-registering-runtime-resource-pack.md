A runtime resource pack is an object, which can be created via `RuntimeResourcePack.create`. In this example, we create a `RuntimeResourcePack` object as a static final field.

```java
public class TestBRRP {
  public static final RuntimeResourcePack PACK = RuntimeResourcePack.create(new Identifier("tutorial", "example_rrp"));
}
```

## Register on initialization

Finishing creating, the resource pack should be registered in order to be usable when loaded. In this case, we add language files for runtime resource pack in a static code block. Typically, you can register in the `onInitialize` in the `main` entrypoint.

```java
public class TestBRRP extends ModInitializer {
  public static final RuntimeResourcePack PACK = RuntimeResourcePack.create(new Identifier("tutorial", "example_rrp"));

  static {
    PACK.addLang(new Identifier("tutorial", "en_us"),
      new JLang().entry("my_custom_key", "This sentence is generated in the runtime resource pack!"));
  }

  @Override
  public void onInitialize() {
    RRPCallback.BEFORE_VANILLA.register(b -> b.add(PACK));
  }
}
```

After the game starts, run command `/tellraw @s {"translate": "my_custom_key"}` in the world. If the text that pops up is what you have defined in your runtime resource pack, your runtime resource pack is successfully registered.

## Register when loaded

The approach mentioned just now is the simplest approach, but has a shortback: if you modifies the process of the generation, even if you have modified and hotswapped the code, the modification does not effect. The reason is easy to understand: on initialization, these resources have been generated and written to your `PACK`, and will not be generated again, unless you restart the game.

The solution to this issue is also simple: generate resources and add to `PACK` each time reloaded. In the following example, each loading uses the same `PACK` object instead of creating a new; when loading resources, the content of `PACK` will be empties and regenerated.

```java
public class TestBRRP extends ModInitializer {
  public static final RuntimeResourcePack PACK = RuntimeResourcePack.create(new Identifier("tutorial", "example_rrp"));

  private static void generate() {
    PACK.addLang(new Identifier("tutorial", "en_us"),
      new JLang().entry("my_custom_key", "This sentence is generated in the runtime resource pack!"));
  }

  @Override
  public void onInitialize() {
    RRPCallback.BEFORE_VANILLA.register(b -> {
      PACK.clearResources();
      generate();
      b.add(PACK);
    });
  }
}
```

Now each time you load resources, no matter game generation, entering world, or `F3+T`, or `/data` command, the `generate()` will be invoked. When you modify the method, hotswap, and press `F3+T` in the game, re-run the `/tellraw` command, you can see the changes in the language file.

Of course, you should only do this in the developemt environment. Don't do this when publishing the mod, because after publishing there is no need of modifying code or hotswapping when the game is running. It's totally a waste to generate the same resources on each loading.

## Conditional resource

We've known that the runtime resource pack includes both client resources and server data. If you launch a dedicated server, any client resources except language file is useless. Also, if you make it generate resources each time loading resources, you may specify the type of the resource to generate — when Minecraft finishes initialization or you press `F3+T`, only client resource is readed, and you only need to generate client resources. When you enter world, start a server, or run `/reload`, you only need to generate server data. Therefore, you need to use conditional resource.

`SidedRRPCallback` (or `RRPCallbackConditional` previously, renamed for compatibility to ARRP main) is an interface similar to `RRPCallback`. On each loading of resource, a parameter that stands for the resource type is also passed into. You can control which to generate according to this parameter. For example:

```java
public class TestBRRP extends ModInitializer {
  public static final RuntimeResourcePack PACK = RuntimeResourcePack.create(new Identifier("tutorial", "example_rrp"));

  private static void generateClientResources() {
    PACK.addModel(...);
  }

  private static void generateServerData() {
    PACK.addLootTable(...);
  }

  @Override
  public void onInitialize() {
    SidedRRPCallback.BEFORE_VANILLA.register((t, b) -> {
      PACK.clearResources();
      if (type == ResourceType.CLIENT_RESOURCES) generateClientResources();
      else if (type == ResourceType.SERVER_DATA) generateServerData();
      b.add(PACK);
    });
  }
}
```

Take note that language file could be seen as an exception. Language file belongs to client resource, but some of language files are used even if in the dedicated server.

## Dump the resource pack

Sometimes your runtime resource pack works below your expectation. How to see the content of the runtime resource pack generated? You can dump (or export) the resource pack, through `dump()` method. You can also set `dump assets` property to `true` in `rrp.properties` in the `config` folder, and then when the resource pack is closed, all runtime resource packs will be exported to `rrp.debug` folder.

## Async resource

ARRP mod, which this mod is based on, provides the feature of async resource and lazy resource. Async resource and lazy resource will not be generated when written into the resource pack, but will be generated only when read. If read again, they will not be generated again. Async resource also uses multithread. In most cases this approach is not recommended unless you're sure to do.