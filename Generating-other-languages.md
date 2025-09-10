For other languages, you need to pass what language you want to generate from Crowdin using the method `language`.

The language will only be generated if is configured as a [Target Language](https://support.crowdin.com/project-settings/languages/#target-languages)

```java
FabricDataGenerator.Pack pack = gen.createPack();
pack.addProvider((output, futures) -> CrowdinLanguageProvider.language(output, futures, CrowdinLanguages.PT_BR));
pack.addProvider((output, futures) -> CrowdinLanguageProvider.language(output, futures, CrowdinLanguages.ES_ES));

/*
Not Recommended: You can also pass the Minecraft/Crowdin locale code instead of CrowdinLanguages instance.
                 The system will try to convert into a CrowdinLanguages instance.
*/
pack.addProvider((output, futures) -> CrowdinLanguageProvider.language(output, futures, "fr"));
```