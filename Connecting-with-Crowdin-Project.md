```java
public class MyDatagenEntry implements DataGeneratorEntrypoint {

  @Override
  public void onInitializeDataGenerator(FabricDataGenerator gen) {
    FabricDataGenerator.Pack pack = gen.createPack();

    pack.addProvider(CrowdinLanguageProvider::defaultLanguage);
    pack.addProvider((output, futures) -> CrowdinLanguageProvider.language(output, futures, "pt_br", "pt-BR"));
  }
}
```