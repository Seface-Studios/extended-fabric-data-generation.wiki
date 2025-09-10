## Configuring Project

To use the `CrowdinLanguageProvider`, you need to configure your connection with Crowdin API with following data.
|              |      Type      |                                                        Description                                                        |
|:------------:|:--------------:|:-------------------------------------------------------------------------------------------------------------------------:|
| Token        |     String     | The API Token used to connect the App between Crowdin API. Can be generated [here](https://crowdin.com/settings#api-key). |
| Project ID   |     String     | The project id to be consulted.                                                                                           |
| Organization | String \| null |                                                                                                                           |

--- 

### Sensitive information exposed (Not Recommended)
Use this case only for test mods where only you will have access to the source code and jar.

Otherwise, your API key will be exposed and depending on the scopes chosen, modifications to the translations may be made.

```java
public class MyDatagenEntry implements DataGeneratorEntrypoint {

  @Override
  public void onInitializeDataGenerator(FabricDataGenerator gen) {
    FabricDataGenerator.Pack pack = gen.createPack();

    CrowdinLanguageProvider.setToken("my_token");
    CrowdinLanguageProvider.setProjectId("my_project_id");
    CrowdinLanguageProvider.setOrganization(null); // If you are not using Crowdin Enterprise, you can set as null.

    // ... your added providers
  }
}
```

---

### Sensitive information not exposed (with Environment Variables)

First of all you need to create a new `gradle.properties` file that should be ignored by your repository or in compilation; The recommendation is `~/.gradle/gradle.properties`, which is already ignored for both.

```gradle.properties
crowdin_token=my_token
crowdin_project_id=my_project_id

# Leave it blank if you are not using Crowdin Enterprise.
crowdin_organization=
```

Now you need to make a small change on runDatagen gradle task at your `build.gradle`.

```build.gradle
runDatagen {
  outputs.dir file("src/testmod/generated")
  classpath += sourceSets.testmod.runtimeClasspath

  // Loads a private gradle.properties with the sensitive informations
  def privateProperties = file(".gradle/gradle.properties")
  def localProps = new Properties()

  if (privateProperties.exists()) {
    privateProperties.withInputStream { stream ->
      localProps.load(stream)
    }
  }

  environment "CROWDIN_TOKEN", localProps.getProperty("crowdin_token")
  environment "CROWDIN_PROJECT_ID", localProps.getProperty("crowdin_project_id")
  environment "CROWDIN_ORGANIZATION", localProps.getProperty("crowdin_organization")
}
```

And now you can call this environment variables on your DataGeneratorEntrypoint:

```java
public class MyDatagenEntry implements DataGeneratorEntrypoint {

  @Override
  public void onInitializeDataGenerator(FabricDataGenerator gen) {
    FabricDataGenerator.Pack pack = gen.createPack();

    CrowdinLanguageProvider.setToken(System.getenv("CROWDIN_TOKEN"));
    CrowdinLanguageProvider.setProjectId(System.getenv("CROWDIN_PROJECT_ID"));
    CrowdinLanguageProvider.setOrganization(System.getenv("CROWDIN_ORGANIZATION"));

    // ... your added providers
  }
}
```