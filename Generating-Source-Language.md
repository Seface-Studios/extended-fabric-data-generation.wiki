You can generate your source language using the method `defaultLanguage`.

```java
FabricDataGenerator.Pack pack = gen.createPack();
pack.addProvider((output, futures) -> CrowdinLanguageProvider.defaultLanguage(output, futures, CrowdinLanguages.EN_US));
```

Or if your project's source language is English (US), you can simple pass `CrowdinLanguageProvider::defaultLanguage` on `addProvider` method.

```java
FabricDataGenerator.Pack pack = gen.createPack();
pack.addProvider(CrowdinLanguageProvider::defaultLanguage);
```