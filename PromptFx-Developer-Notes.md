# Building PromptFx

PromptFx uses the [Java](https://www.oracle.com/corporate/features/understanding-java-9-modules.html) [module system](https://www.baeldung.com/java-9-modularity), which has some advantages but can complicate the build process. Some common issues and fixes are described below.

## IntelliJ

IntelliJ run/debug configurations (in the `Run/Edit Configurations...` dialog) may need to be modified to run/debug PromptFx.

When running the PromptFx application within IntelliJ, you'll need to add a few VM options to explicitly open modules for use with `TornadoFx` (`--add-opens javafx.graphics/javafx.scene=tornadofx,javafx.graphics/javafx.scene=tornadofx`):

- ``--add-opens javafx.graphics/javafx.scene=tornadofx``
- ``--add-opens javafx.controls/javafx.scene.control.skin=tornadofx``
- ``--add-reads kotlin.stdlib=kotlinx.coroutines.core``

![image](https://github.com/aplpolaris/promptfx/assets/13057929/d588915c-a8bf-47d7-8b34-b1889fe6ba38)

When running tests within IntelliJ, you may need to add an `--add-reads kotlin.stdlib=kotlinx.coroutines.core`:

![image](https://github.com/aplpolaris/promptfx/assets/13057929/ad38cf1b-f68b-403f-9efe-550457cb40b2)

## Running Tests

PromptFx uses [JUnit5 Tags](https://www.baeldung.com/junit-filtering-tests) to customize test execution. In IntelliJ, you can selectively execute integration tests using the `Tags` configuration option in the `Run/Debug Configurations` dialog:

![image](https://github.com/user-attachments/assets/2cc67364-5f77-40a0-bf1c-958bae7603f6)

By default, tests tagged with `gemini` and `openai` are excluded when running `mvn test` from the command-line. (Working on ways to run groups individually from the command-line but for no swap out the `<excludedGroups>` portion of the `maven-surefire-plugin` in the promptkt pom file.)

## Platform-Specific Builds

### Maven Releases

Use the platform-specific release profiles `windows macos mac64 linux` to create platform-specific jars and executables, e.g.

```bash
mvn package -Plinux -DskipTests
```

### Platform-Specific Distributions

The distribution project (`promptfx-distribution`) builds distribution zips for PromptFx using Gradle.

In the `promptfx` folder, perform release as usual:
```bash
mvn release:prepare
mvn release:perform
```

Then checkout the tag created during release and deploy platform-specific releases:
```bash
for PLATFORM in windows macos mac64 linux; do
     mvn clean deploy -P$PLATFORM,release -DskipTests;
done
```

> This doesn't quite work for deploying all platform-specific jars to maven central just yet.

Then, in the `promptfx-distribution` folder, build distribution zips (locally):
```bash
git clone https://github.com/googlecode/blaisemath.git
cd promptfx-distribution
./gradlew zipAll
```