If you're encountering any issue with lsfg-vk, follow this guide to troubleshoot and report your findings properly.

# Troubleshooting basic issues

(This section is a TODO)

# Reporting issues properly

It doesn't help if you join the channel and say "it doesn't work" or "this is broken". You need to provide as much information as possible.

### Getting a detailed log file

You will need a Debug build for these steps! Replace `Release` with `Debug` in the compilation flags.

First, you should install the Vulkan Validation Layers using the corresponding command below:
```bash
# on Arch Linux-based systems 
sudo pacman -S vulkan-validation-layers
# on Ubuntu
sudo apt install vulkan-validationlayers
# on Fedora
sudo dnf install vulkan-validation-layers
# on NixOS (temporary)
nix-shell -p vulkan-validation-layers
```

Instead of running the program with `VK_INSTANCE_LAYERS="VK_LAYER_LS_frame_generation"`, launch it with `VK_INSTANCE_LAYERS="VK_LAYER_LS_frame_generation:VK_LAYER_KHRONOS_validation"` instead. This will give some useful validation output.

Also, add `VK_LOADER_DEBUG=all` and `LSFG_LOG_DEBUG=context,hooks,layer` to your launch argument.

If you're running the game from your command line, you might get a lot of debug output now, that you might want to store in a file. Append `2>&1 > output.log` to the run command and prepend `LSFG_LOG_FILE=output2.log`
```bash
LSFG_LOG_FILE=output2.log ... <your app> 2>&1 > output.log
```
If you're running on steam, you should clear steams log file before starting the app:
```bash
$ truncate -s 0 ~/.steam/steam/logs/console-linux.txt
# then launch the game from the menu
```

Send the `output.log` or the `console-linux.txt` alongside your other findings.

### Reporting the problem

Head into the "[Linux] LSFG-DXVK" forum on the Lossless Scaling discord. Include all the information about your environment:
1. What Linux distro are you on?
2. How familiar are you with Linux? (Let us know if you're a linux newcomer!)
3. How did you obtain the liblsfg-vk.so file? How did you compile it?
4. Are you running the game through Steam? Have you tried running it without Steam from the command line?
5. Is the game running natively on Linux or in Proton? (Is it a Windows game, or does it have a Linux version?)
6. Are you using gamescope? 

Detail exactly what you're encountering. Attach photos and videos if possible. Tell us if it worked before.\
If you've done all that, send your message and wait patiently, we're extremely busy! <3
