# Introduction
This Indigo 6.0+ plugin allows Indigo to control a Niles Audio Multi-Zone Receiver (ZR-4 or ZR-6) without the need to purchase additional keypads or control points from Niles Audio (though the plugin can work in tandem with those as well.) This plugin connects via a serial connection to the Niles Audio Receiver and is able to both read and set nearly all aspects of the device.

_**INDIGO 6 IMPORTANT NOTE:**_ The Indigo 6 version of this plugin is end-of-life with respect to new development, however the latest stable version on Indigo 6 is [still available](https://github.com/RogueProeliator/IndigoPlugins---Niles-Audio-Receiver/releases/tag/v1.1.19) on the releases page and is working as expected at the moment. Please consider an upgrade to Indigo 7 to support further development of our favorite HA platform!

# Hardware Requirements
This plugin should work with both the four and six zone receivers, ZR-4 and ZR-6 respectively, from Niles Audio. It does not require any additional hardware (such as keypads or touchscreens) for setup or operation... in fact, this plugin was originally conceived and built to avoid spending additional money on those! The plugin is able to control up to two additional slave ZR-6 receivers, allowing up to 18 zones of distributed audio.

# Installation and Configuration
### Obtaining the Plugin
The latest released version of the plugin is available for download in the Releases section... those versions in beta will be marked as a Pre-Release and will not appear in update notifications. Best option is through the Indigo Plugin Store, however.

### Configuring the Plugin
Upon first installation you will be asked to configure the plugin; please see the instructions on the configuration screen for more information. Most users will be fine with the defaults unless an email is desired when a new version is released.
![](<Documentation/Doc-Images/PluginConfig.png>)

# Plugin Devices
### Receiver Devices
You will need to create a new Niles Audio Receiver device in Indigo for each **MASTER** receiver; note that all control of slaves devices goes through the master, so only one receiver should be created in Indigo. In the Device Settings you will need to set a couple of options such as selecting the serial port and, optionally, adding source information / labels:
![](<Documentation/Doc-Images/ReceiverDeviceConfig.png>)

### Audio Zones
After the receiver has been created, you must create an Indigo device for each zone attached to the receiver (or its slave receivers). In the Device Settings you will need to set a couple of options including selecting the receiver to which this zone is attached and the number of the zone (on the receiver). Note that slave receivers continue the numbering scheme from the master, so for ZR-6 receivers the master's zones are numbered 1 to 6, the first slave 7 to 12 and the second slave 13 to 18:
![](<Documentation/Doc-Images/ZoneDeviceConfig.png>)

Slave receivers continue the zone numbering sequence from the master (e.g., master 1–6, slave1 7–12, slave2 13–18).

# Available Actions
- Receiver-level actions: `All Zones Off`, `Mute All Zones`, and `Tune to Station` (FM ###.# or AM ####).
- Zone-level actions: `Power On/Off`, `Toggle Power`, `Set Source` (1–6), `Set Volume` (absolute via incremental steps), `Adjust Volume` (steps), `Set Mute`, `Toggle Mute`.

Notes:
- Volume commands use the receiver's incremental volume functions (the protocol does not provide an absolute volume write). Large volume changes are executed as repeated step commands; each step is rate-limited (roughly 0.1–0.15s per step) due to the receiver's protocol.
- Mute is a toggle function in the protocol; the plugin will only send a toggle when a change is required (the plugin compares the desired state to the current state before sending).
- For zone power and volume operations that depend on current states (volume, mute), enable polling if you have external controls (keypads) that can change states outside Indigo.

# Device States and Behavior
The plugin tracks and exposes these states for zone devices: `isPoweredOn`, `isMuted`, `volume` (0–38), `source` (1–6), `bassLevel`, `trebleLevel`. For receiver devices it exposes `connectionState` and `isConnected`.

- Dimmer devices (`nilesAudioZoneDimmer`) also update `brightnessLevel` (0–100) and `onOffState` so native Indigo dimmer controls map to zone volume and power.
- Polling: The receiver device has a `zonePollInterval` (seconds). A value of `0` disables polling. When polling is enabled the plugin will activate each zone and query its status periodically.

Advanced:
- Use the menu option to `Upgrade legacy zone devices to dimmer type` to convert `nilesAudioZone` devices to `nilesAudioZoneDimmer` (preserves states and properties).
- The plugin provides a menu to send arbitrary commands to the receiver for debugging or advanced operations.

If you'd like, I can also add updated screenshots and example configurations to the wiki.

```
