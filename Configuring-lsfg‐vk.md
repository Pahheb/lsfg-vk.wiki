Configuring lsfg-vk is done by environment variables. Let's quickly go through setting an environment variable:
1. If you're running from the command line, put the environment variables in this format before the command you are running:
  ```bash
  $ VARIABLE_NAME="value" EXAMPLE_PATH="/path/to/something" NUMBER_VARIABLE=5 command
  ```
2. If you're running through Steam, add the environment variables followed by `%COMMAND% into the launch arguments:
  ```bash
  SOME_VARIABLE=1 %COMMAND%
  ```

### Supported environment variables

The following is a table of supported environment variables, their usage and recommended values, as well as some notes.
Variable|Recommended Value|Description|Notes
-|-|-|-
`ENABLE_LSFG`|1|Enables the frame generation layer.|
`LSFG_MULTIPLIER`|2-4|Traditional FPS multiplier value.|If you set this value higher than your hardware supports, your game will crash. Try lowering this if you encounter any issues.
`LSFG_DLL_PATH`||Override where lsfg-vk looks for Lossless Scaling. Specify the Lossless.dll file here, if you installed LS in a different location.
`LSFG_LOG_DEBUG`||List of modules to enable debugging for.|This only works on Debug builds.
`LSFG_LOG_FILE`||Write all messages to a file in addition to the console|
`LSFG_HDR`|1 when using HDR|Switches the shaders to HDR mode|Do not set this flag if you're not using HDR

Usually, specifying `ENABLE_LSFG=1` and `LSFG_MULTIPLIER` is enough:
```
$ ENABLE_LSFG=1 LSFG_MULTIPLIER=4 vkcube
```