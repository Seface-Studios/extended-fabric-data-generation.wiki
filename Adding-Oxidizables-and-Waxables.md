```java
public class MyModCopperDataMapProvider extends CopperBehaviorDataMapProvider {
  public MyModCopperDataMapProvider(FabricDataOutput output, CompletableFuture<HolderLookup.Provider> lookup) {
    super(output, lookup);
  }

  @Override
  public void generate(HolderLookup.Provider lookup, Consumer<CopperBlockBehaviorDataMap> consumer) {
    this.addOxidizable(Blocks.COPPER_BLOCK, Blocks.WEATHERED_COPPER);
    this.addOxidizable(Blocks.WEATHERED_COPPER, Blocks.EXPOSED_COPPER);

    this.addWaxable(Blocks.EXPOSED_COPPER, Blocks.WEATHERED_COPPER);
    this.addWaxable(Blocks.WEATHERED_COPPER, Blocks.COPPER_BLOCK);
  }
}
```

```java
public class MyDatagenEntry implements DataGeneratorEntrypoint {

  @Override
  public void onInitializeDataGenerator(FabricDataGenerator gen) {
    FabricDataGenerator.Pack pack = gen.createPack();

    pack.addProvider(MyModCopperDataMapProvider::new);version.
  }
}
```