The VIA Processor of picoG does a variety of things, in order to prepare it for running on a target. This is both for functional purposes (like replacing VI stubs with calls to GPIO and other target-specific instructions), and also to reduce the memory required to run the VIA on the target (such as reducing variable name lengths and removing duplicate constants).

*   Replaces target function stub VIs (e.g. GPIO, STDIO, System, etc.) with VIA instructions
*   Removes comments
*   Removes extra whitespace
*   Renames the Top-Level VI as "main" - since picoG will run "main" at startup.
*   Removes duplicate constants (like Boolean "true" and "false" constants, which only take up memory space)
*   Removes JavaScriptInvoke instructions (which are used by Web VIs)
*   Renames variables to reduce their string length, converting "local" to "v" and Decimal N to Hex X (e.g. "local0" becomes "v0" and "local11" becomes "vA")
*   \[Not Yet\] Removes dead code branches (e.g. automatic error handling that kills applications if an unhandled error occurs)

Note: When deploying to a target, picoG saves the processed VIA file into a folder named "pico" that lives next to the \*.via.txt file of the Web VI's build output folder.

Currently, the VIA Processor is a VI here: [PicoG-Processor/minivia.vi](https://github.com/PicoG/PicoG/blob/main/PicoG-Processor/minivia.vi)

![](https://user-images.githubusercontent.com/381432/128749540-19cca0a7-ef34-43c8-b84d-02ad878e8add.png)