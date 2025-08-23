```java
public class ModCompostablesDataMapProvider extends CompostablesDataMapProvider {
  public ModCompostablesDataMapProvider(FabricDataOutput output, CompletableFuture<HolderLookup.Provider> registryLookup) {
    super(output, registryLookup);
  }

  @Override
  public void generate(HolderLookup.Provider registryLookup, Consumer<CompostableDataMap> consumer) {
    this.addCompostable(Items.ACACIA_BOAT, 0.25F);
    this.addCompostable(Blocks.ACACIA_LOG.asItem(), 1.0F);
  }
}
```

```java
public class MyDatagenEntry implements DataGeneratorEntrypoint {

  @Override
  public void onInitializeDataGenerator(FabricDataGenerator gen) {
    FabricDataGenerator.Pack pack = gen.createPack();

    pack.addProvider(ModCompostablesDataMapProvider::new);
  }
}
```