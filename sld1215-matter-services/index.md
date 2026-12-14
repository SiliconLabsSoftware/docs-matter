# Matter Services

Matter Services is a Silicon Labs–specific set of features that allows a Matter device to connect directly to external systems, such as an MQTT broker or an HTTPS update server, without a Matter controller. Control through `chip-tool` or any other Matter controller remains available.

## Features


| Feature                                   | Description                                                                                                                                                                              |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [MQTT Services](./mqtt-services/index.md) | Translates between the MQTT layer and the Matter layer. Publishes selected Matter attribute changes to an MQTT broker over TLS, and converts MQTT command messages into Matter commands. |
| [HTTPS OTA](./https-ota/index.md)         | Downloads a firmware image from a vendor-hosted web server over TLS and updates the device, alongside the standard Matter OTA (BDX) method.                                              |




## Prerequisites

- **Board** — SiWx917 BRD4338A
- **Reference application** — Dual-stack Thermostat (`matter_wifi_soc_thermostat_dual_stack_freertos`)
- **Network** — Wi-Fi access point, with the following on the same network:
  - An MQTT broker, such as Mosquitto (MQTT Services).
  - A web server that supports HTTPS and Range requests (HTTPS OTA).



## Build Guide



### Creating the Reference Project in Studio

1. Go to **Home**, and select **Matter** projects.
  ![Matter projects home](./images/matter-projects-home.png)
2. Filter the projects by the keyword **Dual**, then select the dual-stack thermostat reference project.
  ![Filter Dual Stack Thermostat](./images/dual-stack-thermostat-filter.png)
3. Select target device **BRD4338A**.
  ![Select target BRD4338A](./images/select-target-brd4338a.png)
4. Configure the project as shown in the screenshot.
  ![Configure project](./images/configure-project.png)
5. Select **Finish** to create the project.
  ![Project created](./images/project-created.png)

   > **Note:** If project generation fails, force generate the project.
   >
   > ![Force generate](./images/force-generate.png)

6. After generation succeeds, select **Open in VS Code**.



### Configuration

Each feature requires server details: the MQTT broker for MQTT Services, and the OTA server for HTTPS OTA. Provisioning with `provision.py` is the primary method. Compile-time header defines are intended for development only.

- [MQTT Services — Build and Configuration](./mqtt-services/build-and-configuration.md)
- [HTTPS OTA — Build and Configuration](./https-ota/build-and-configuration.md)



### Build and Flash

When the server details are provisioned, flash the application image after provisioning, because `provision.py` loads the Generator Firmware onto the board.

1. In VS Code, select the build icon next to the project name.

  ![Open in VS Code and build](./images/open-vscode-build.png)

2. After the build completes, check the VS Code terminal for logs similar to the following image.

  ![Build success logs](./images/build-success-logs.png)

3. If the device is connected to the workstation, select the flash icon next to the project name in Studio, or use Commander to flash the image.

  ![Flash device](./images/flash-device.png)



### Testing

- [MQTT Services — Testing](./mqtt-services/testing.md)
- [HTTPS OTA — Testing](./https-ota/testing.md)

