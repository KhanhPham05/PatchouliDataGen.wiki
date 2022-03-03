In order to use the library, you need to use `GatherDataEvent`

**Reminder :** `GatherDataEvent` implements `IModEventBus` so we have to use `Bus.MOD`

# Example

```java
import [...]

@Mob.EventBusSubscriber(modid = YOUR_MOD_ID, bus = Bus.MOD)

public class GatherData {
    public GatherData{}

    @SubscribeEvent
    public static void gatherDataEvent(GatherDataEvent event) {
         DataGenerator data = event.getDataGenrator();
         data.addProvider(new ExamplePatchouliBook(data, "book_name", YOUR_MOD_ID));
    }
}
```