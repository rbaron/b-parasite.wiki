Each firmware sample in the [code/nrf-connect/](https://github.com/rbaron/b-parasite/tree/main/code/nrf-connect) directory is a [nRF Connect SDK](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/index.html) projects.

# With nRF Connect for Desktop + Visual Studio Code
This is the [usual way of building the nRF Connect SDK samples](https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/gs_programming.html#building-with-vsc). The only caveat is that, for each sample here, you also need to add the `code/nrf-connect/prstlib/` directory to your workspace in addition to the sample directory itself. The `prstlib/` contains common source code for reading sensors and also common board definitions. There is a `.code-workspace` file inside each sample that does this automatically.

We support [different nRF52 SoCs in different hardware versions](https://github.com/rbaron/b-parasite/wiki/Hardware-Versions), and you can select them as normally done in the nRF Connect VSCode extension:

![image](https://user-images.githubusercontent.com/1573409/206266899-b39159a9-d21e-42a7-aa75-d42995cd3c8a.png)

# With Docker
For example, let's build the `ble` sample for the `nRF52840`, revision `1.2.0`.

## Step 1.
From the repo's root directory, cd into `code/nrf-connect/`:
```
cd code/nrf-connect/
```

## Step 2.

With docker, mount the `code/` directory and set the working dir to the sample you want to build. Select the board and revision to build for:
```
docker run --rm -v ${PWD}:/code -w /code/samples/ble nordicplayground/nrfconnect-sdk:v2.2-branch west build --build-dir ./build --pristine --board bparasite_nrf52840@1.2.0
```
The output will be in `code/nrf-connect/samples/ble/build/zephyr/zephyr.hex`.

# [Experimental/Advanced/Fun Party Trick] With GitHub Codespaces
[GitHub Codespaces](https://github.com/features/codespaces) let you run an instance of VS Code directly in your browser. More importantly, it also supports plugins, including [nRF Connect for VS Code](https://www.nordicsemi.com/Products/Development-tools/nrf-connect-for-vs-code)! This PR introduces `.devcontainer/devcontainer.json`, which configures a Codespace with both the nRF VS Code plugin, as well as the whole nRF Connect SDK + toolchain. This lets you edit code and build the sample straight in your browser.

1. Go to [Codespaces](https://github.com/codespaces) and click "New codespace"
3. Select `rbaron/b-parasite`, branch `nrf-connect`
2. Wait. The underlying Docker image is pretty big and the build might fail. It worked on the second try for me
3. Once the codespace is ready, navigate to `code/nrf-connect/samples/ble`, select `ble.code-workspace` and click on "Open workspace". This makes sure both the `ble` sample and the `prstlib` are present in the workspace
4. Build the sample normally, as described in the [nRF Connect SDK docs](https://nrfconnect.github.io/vscode-nrf-connect/get_started/build_app_ncs.html)
5. Download the built sample from `ble/build/zephyr/zephyr.hex`

