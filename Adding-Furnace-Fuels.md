```java
public class ModFurnaceFuelsDataMapProvider extends FurnaceFuelsDataMapProvider {
  public ModFurnaceFuelsDataMapProvider(FabricDataOutput output, CompletableFuture<HolderLookup.Provider> lookup) {
    super(output, lookup);
  }

  @Override
  public void generate(HolderLookup.Provider lookup, Consumer<FurnaceFuelsDataMap> consumer) {
    this.addFuel(Items.GLOW_BERRIES, 20);
    this.addFuel(Blocks.STONECUTTER.asItem(), 5);
  }
}
```

```java
public class MyDatagenEntry implements DataGeneratorEntrypoint {

  @Override
  public void onInitializeDataGenerator(FabricDataGenerator gen) {
    FabricDataGenerator.Pack pack = gen.createPack();

    pack.addProvider(ModFurnaceFuelsDataMapProvider::new);
  }
}
```