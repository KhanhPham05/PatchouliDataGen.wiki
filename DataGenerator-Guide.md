In order to use the library, you need to use `GatherDataEvent`

**Reminder :** `GatherDataEvent` implements `IModEventBus` so we have to use `Bus.MOD`

## Step 1: Using `GatherDataEvent`
Because the library use `DataProvider` which is a part of data generator so it is required to use `GatherDataEvent`

```java
import [...]

@Mod.EventBusSubscriber(modid = YOUR_MOD_ID, bus = Bus.MOD)
public class GatherData {
    public GatherData{}

    @SubscribeEvent
    public static void gatherDataEvent(GatherDataEvent event) {
         DataGenerator data = event.getDataGenrator();
         data.addProvider(new ExamplePatchouliBook(data, "book_name", YOUR_MOD_ID));
    }
}
```

## Stel 2: Using `PatchouliBookProvider`
This class is mandatory to create your own patchouli book:

In this class, you have to implements the method `buildPages(Consumer<BookElement>)`

For example, see : [Example Class](https://github.com/KhanhPham05/PatchouliDataGen/blob/master/src/main/java/com/khanhpham/patchoulidatagen/examplecode/PatchouliGeneratorImpl.java)