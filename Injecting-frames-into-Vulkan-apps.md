This document details the process of injecting frames into a Vulkan app. It describes the mechanism currently in use in lsfg-vk. This is not a guide, nor a tutorial. This is a technical document explaining what I did and how it works.

### Injecting into a Vulkan app

There's plenty of ways to hook into a Vulkan app. At first this project used an LD_PRELOAD approach, where dlopen, dlsym and dlclose wereh
