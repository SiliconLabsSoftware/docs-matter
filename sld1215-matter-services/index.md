# Matter Services

Build the SiWx917 BRD4338A dual-stack thermostat (`matter_wifi_soc_thermostat_dual_stack_freertos`) to evaluate Matter together with an MQTTS bridge and vendor HTTPS OTA. Create the project, configure both services, then build and flash.

## Creating Thermostat Demo in Studio

1. Go to **Home**, select **Matter** projects.

   ![Matter projects home](./images/matter-projects-home.png)
2. Filter projects with the **Dual** keyword and select the thermostat project.

   ![Filter Dual Stack Thermostat](./images/dual-stack-thermostat-filter.png)
3. Select target device **BRD4338A**.

   ![Select target BRD4338A](./images/select-target-brd4338a.png)
4. Configure the project as below.

   ![Configure project](./images/configure-project.png)
5. Once **Finish** is selected, the project is created.

   ![Project created](./images/project-created.png)
6. Sometimes generation fails during project creation. Force generate if generation fails.

   ![Force generate](./images/force-generate.png)
7. Once generation is successful, select **Open in VS Code**.

Leave the project open. Configure both services in the next section before you build.

## Configuration

A successful build needs both services configured:

- **[MQTTS Bridge](./mqtts-bridge/index.md)** — broker, TLS, and reconnect settings; then attribute reports and command inject
- **[HTTPS OTA](./https-ota/index.md)** — OTA URL, TLS, and the `https-ota` shell; then the download and apply steps

## Build and flash

1. In VS Code, select the build icon beside the project name.

   ![Open in VS Code and build](./images/open-vscode-build.png)
2. Build should complete successfully. You will see logs like below in the VS Code terminal.

   ![Build success logs](./images/build-success-logs.png)
3. If the device is attached to the workstation, select the flash icon beside the project name in Studio, or use Commander to flash the image.

   ![Flash device](./images/flash-device.png)

After the image is flashed, run the tests in each guide:

- [MQTTS Bridge — How to Test](./mqtts-bridge/index.md#how-to-test)
- [HTTPS OTA — How to Test](./https-ota/index.md#how-to-test)
