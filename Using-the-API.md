# Using the API
In order to explain the full extent of the API, an example mod will be created. It is assumed that you are already familiar with Fabric.

Let us start with your main mod file, ExampleMod.java:
```
public final class ExampleMod implements ModInitializer {
    // Defining our modid
    public static final String MODID = "examplemod";
    // Defining access to our attribute
    public static final IAttribute MAGIC = PlayerAttributes.find(new Identifier(MODID, "magic"));
    
    @Override
    public void onInitialize() {
        
    }
```