```java
public class MyModBiomeModifierProvider extends ForgeBiomeModifierProvider {
  public MyModBiomeModifierProvider (FabricDataOutput output, CompletableFuture<HolderLookup.Provider> lookup) {
    super(output, lookup);
  }

  @Override
  public void generate(HolderLookup.Provider lookup, Consumer<ForgedBiomeModifier> consumer) {
    ForgedBiomeModifier.Builder.biomeModifier(this.loader)
      .type(ForgedBiomeModifierTypes.ADD_FEATURES)
      .biomes(BiomeTags.IS_FOREST)
      .features(MyModConfiguredFeatures.CUSTOM_FEATURE)
      .step(GenerationStep.Decoration.VEGETAL_DECORATION)
      .save(consumer);
  }
}
```

We also have the `NeoForgeBiomeModifierProvider` that can be used in replace of `ForgeBiomeModifierProvider` top generate the biome modifiers for NeoForge version.

This doesn't mean that you need to create two different providers with same data to generate for both versions, you can configure your `DataGeneratorEntrypoint` in the following way:

```java
public class MyDatagenEntry implements DataGeneratorEntrypoint {

  @Override
  public void onInitializeDataGenerator(FabricDataGenerator gen) {
    FabricDataGenerator.Pack pack = gen.createPack();

    pack.addProvider(MyModBiomeModifierProvider::new); // By default register for Minecraft Forge version.
    pack.addProvider(
        (output, futures) -> new MyModBiomeModifierProvider(output, futures)
            .setForgedModLoader(ForgedModLoaders.NEOFORGE)); // This will use the same data from Minecraft Forge version to generate for NeoForge version.
  }
}
```

The opposite can also be done if in your provider you chose to extend `NeoForgeBiomeModifierProvider` instead of `ForgeBiomeModifierProvider`.