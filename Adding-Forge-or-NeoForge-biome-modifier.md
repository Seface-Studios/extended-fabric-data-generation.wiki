```java
public class MyModBiomeModifierProvider extends ForgeBiomeModifierProvider {
  public ModForgeBiomeModifierProvider(FabricDataOutput output, CompletableFuture<HolderLookup.Provider> lookup) {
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