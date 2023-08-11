# Build Troubleshooting

PromptFx uses the [Java](https://www.oracle.com/corporate/features/understanding-java-9-modules.html) [module system](https://www.baeldung.com/java-9-modularity), which has some advantages but can complicate the build process. Some common issues and fixes are described below.

## IntelliJ

IntelliJ run/debug configurations (in the `Run/Edit Configurations...` dialog) may need to be modified to run/debug PromptFx.

When running the PromptFx application within IntelliJ, you'll need to add a few VM options to explicitly open modules for use with `TornadoFx` (`--add-opens javafx.graphics/javafx.scene=tornadofx,javafx.graphics/javafx.scene=tornadofx`):

- ``--add-opens javafx.graphics/javafx.scene=tornadofx``
- ``--add-opens javafx.controls/javafx.scene.control.skin=tornadofx``
- ``--add-reads kotlin.stdlib=kotlinx.coroutines.core``

![image](https://github.com/aplpolaris/promptfx/assets/13057929/55c717ce-46c7-4465-a308-4d0c8c8f7f6b)

When running tests within IntelliJ, you may need to add an `--add-reads kotlin.stdlib=kotlinx.coroutines.core`:

![image](https://github.com/aplpolaris/promptfx/assets/13057929/ad38cf1b-f68b-403f-9efe-550457cb40b2)

