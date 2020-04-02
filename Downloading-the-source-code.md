# Downloading the source code

This page describes how to download all the required repositories to work with laritOS

1. **[optional]** Create source folder:
   ```
   mkdir -p ~/dev/src
   cd ~/dev/src
   ```

1. Clone kernel:
   ```
   git clone https://github.com/lzungri/laritos.git
   ```

1. Clone toolchain:
   ```
   git clone https://github.com/lzungri/laritos-toolchain.git
   ```

1. Clone userland:
   ```
   git clone https://github.com/lzungri/laritos-apps.git
   ```

1. Add environment variables to point to the source code. Add the following lines to your `~/.bashrc`:
   ```bash
   export LARITOS=<path_to_laritos>                   # For example: export LARITOS=~/dev/src/laritos
   export LARITOSTOOL=<path_to_laritos_toolchain>     # For example: export LARITOSTOOL=~/dev/src/laritos-toolchain
   export LARITOSAPPS=<path_to_laritos_apps>          # For example: export LARITOSAPPS=~/dev/src/laritos-apps
   ```