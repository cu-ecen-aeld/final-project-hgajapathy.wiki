# Python based Bluetooth application on Linux using D-Bus and BlueZ

- [Python based Bluetooth application on Linux using D-Bus and BlueZ](#python-based-bluetooth-application-on-linux-using-d-bus-and-bluez)
  - [Introduction](#introduction)
  - [Linux and Bluetooth Architecture](#linux-and-bluetooth-architecture)
  - [Prerequisites](#prerequisites)
  - [Buildroot Setup \& Configuration](#buildroot-setup--configuration)
  - [cmdline.txt and config.txt updates](#cmdlinetxt-and-configtxt-updates)
  - [Integrating cmdline.txt and config.txt updates to Buildroot](#integrating-cmdlinetxt-and-configtxt-updates-to-buildroot)
  - [Bluetooth adapter set-up and verification](#bluetooth-adapter-set-up-and-verification)
  - [Python exmples using D-Bus](#python-exmples-using-d-bus)
    - [Device Discovery](#device-discovery)
    - [Connect \& Disconnect](#connect--disconnect)
    - [Handle Notifications](#handle-notifications)
  - [Appendix](#appendix)

## Introduction

This wiki page will guide you through creating a Python-based application on Linux using D-Bus and BlueZ for Bluetooth communication. This comprehensive guide is designed to help you set up Buildroot for Raspberry Pi and develop an example application that enables you to interact with external Bluetooth devices.

## Linux and Bluetooth Architecture

The architecture section provides a brief overview of the Bluetooth stack on Linux, which is crucial for users to better understand the implementation of Bluetooth applications using D-Bus and BlueZ.

![Architecture](https://www.bluetooth.com/wp-content/uploads/2022/01/03-Bluetooth-Linux-Study-Guide-Linux-and-Bluetooth-1200x628-1.jpg)

The image depicts the Linux and Bluetooth architecture, highlighting the host and Bluetooth controller interaction. BlueZ acts as a bridge between the host and lower layers of the Bluetooth stack, using the Host Controller Interface (HCI) and a standard HCI transport for communication. At the same time, D-Bus APIs enable applications to send and receive messages, abstracting direct interactions with BlueZ functions.

Refer [Bluetooth Linux Developer Study Guide](https://www.bluetooth.com/blog/the-bluetooth-for-linux-developers-study-guide/) for a comprehensive overview of Bluetooth development on Linux systems.

## Prerequisites

Before proceeding, ensure that you have the following prerequisites:

- Raspberry Pi 4
- A Linux host with sufficient disk space and memory to create a Linux image using Buildroot.
- An external Bluetooth device is required. For demonstration purposes, Silicon Labs [Thunderboard BG22 Kit](https://www.silabs.com/development-tools/thunderboard/thunderboard-bg22-kit?tab=overview) is employed.

## Buildroot Setup & Configuration

1. Clone the Buildroot repository:
```
git clone git@github.com:buildroot/buildroot.git
```

2. Change directory to the Buildroot repository:
```
cd buildroot
```

3. Checkout a specific commit in the repository:
```
git checkout 39a2ff16f9
```

4. Generate initial configuration for Raspberry Pi 4:
```
make raspberrypi4_defconfig
```

5. Open the menu configuration interface:
```
make menuconfig
```

6. Select dynamic /dev management using devtmpfs + mdev:
```
System configuration -> /dev management -> Dynamic using devtmpfs + mdev
```

7. Enable brcmfmac-sdio-firmware-rpi firmware package:
```
Target packages -> Hardware handling -> Firmware -> brcmfmac-sdio-firmware-rpi
```

8. Enable brcmfmac-sdio-firmware-rpi-bt firmware package:
```
Target packages -> Hardware handling -> Firmware -> brcmfmac-sdio-firmware-rpi -> brcmfmac-sdio-firmware-rpi-bt
```

9. Enable dbus package:
```
Target packages -> Hardware handling -> dbus
```

10. Enable dbus-glib package:
```
Target packages -> Hardware handling -> dbus-glib
```

11. Enable python3:
```
Target packages -> Interpreter languages and scripting -> python3
```

12. Enable python-gobject external module:
```
Target packages -> Interpreter languages and scripting -> External python modules -> python-gobject
```

13. Enable dbus-python package:
```
Target packages -> Hardware handling -> dbus-python
```

14. Enable bluez-tools package:
```
Target packages -> Networking applications -> bluez-tools
```

15. Enable bluez-utils package:
```
Target packages -> Networking applications -> bluez-utils
```

16. Build CLI client utility:
```
Target packages -> Networking applications -> bluez-utils -> build CLI client
```

17. Build monitor utility:
```
Target packages -> Networking applications -> bluez-utils -> build monitor utility
```

18. Build bluez-utils tools:
```
Target packages -> Networking applications -> bluez-utils -> build tools
```

19. Install deprecated tools:

```
Target packages -> Networking applications -> bluez-utils -> build tools -> install deprecated tools
```

20. To build the Linux image for Raspberry Pi using Buildroot, you can use the following command:

```
make
```

This command will start the build process based on the configuration you have set. It will compile the necessary components, dependencies, and packages specified in the Buildroot configuration files. The resulting output will be a Linux image specifically tailored for the Raspberry Pi board. To flash the Linux image to the SD card, please refer to the instructions on this page: https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Flashing-Images-to-SDCard.

## cmdline.txt and config.txt updates

Once the image is successfully flashed onto the SD card, follow the steps below to manually update `cmdline.txt` and `config.txt` as instructed:

1. Mount the SD card on your computer.

2. Locate the mounted SD card and navigate to its root directory.

3. Find the file named `cmdline.txt` and open it in a text editor.

4. Replace the occurrence of ttyAMA0 with ttyS0 in the cmdline.txt file. An example is shown below.

```
root=/dev/mmcblk0p2 rootwait console=tty1 console=ttyS0,115200
```

5. Save the changes and close the file.

6. Open config.txt in a text editor.

7. Look for the line that contains `dtoverlay=miniuart-bt`.

8. Delete the entire line containing `dtoverlay=miniuart-bt`.

9.  Add a new line at the end of the file and enter `enable_uart=1`. An example is shown below.

```
start_file=start4.elf
fixup_file=fixup4.dat

kernel=zImage

# To use an external initramfs file
#initramfs rootfs.cpio.gz

# Disable overscan assuming the display supports displaying the full resolution
# If the text shown on the screen disappears off the edge, comment this out
disable_overscan=1

# How much memory in MB to assign to the GPU on Pi models having
# 256, 512 or 1024 MB total memory
gpu_mem_256=100
gpu_mem_512=100
gpu_mem_1024=100

# enable autoprobing of Bluetooth driver without need of hciattach/btattach
dtoverlay=krnbt=on

enable_uart=1
```

10. Save the changes and close the file.

12. Once you have made these modifications, you can safely eject the SD card from your computer.

The changes made to `cmdline.txt` and `config.txt` shall be applied when the SD card is used.

## Integrating cmdline.txt and config.txt updates to Buildroot

To integrate the changes into Buildroot, update the `BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE` and `BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE` variables in Buildroot configuration as follows:

1. Open your Buildroot configuration file.

2. Locate the `BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE` variable, which specifies the Raspberry Pi firmware configuration file. Update it to point to the modified `config.txt` file in your overlay. For example:

```
BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE="$(BR2_EXTERNAL_PATH)/path/to/my_overlay/overlays/config.txt"
```

Replace `path/to/my_overlay` with the actual path to your overlay directory.

3. Similarly, locate the `BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE` variable, which specifies the Raspberry Pi firmware cmdline file. Update it to point to the modified `cmdline.txt` file in your overlay. For example:

```
BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE="$(BR2_EXTERNAL_PATH)/path/to/my_overlay/overlays/cmdline.txt"
```

Again, replace `path/to/my_overlay` with the actual path to your overlay directory.

4. Save the changes to your Buildroot configuration file.

5. Run `make` to rebuild Buildroot with the updated configuration.

By updating the `BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE` and `BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE` variables, Buildroot will use your modified `config.txt` and `cmdline.txt` files during the build process. The resulting SD card image will have the updated configuration and cmdline settings.

## Bluetooth adapter set-up and verification

- To manually set up the Bluetooth adapter, follow the instructions provided at this [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Enabling-Built-in-Bluetooth-Module-and-a-GATT-server-application-on-Raspberry-Pi-3-B-Plus#manual-set-up-of-bluetooth-adapter).

- To include an initialization script that does the manual set up as described above, follow the instruction provided at this link [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Enabling-Built-in-Bluetooth-Module-and-a-GATT-server-application-on-Raspberry-Pi-3-B-Plus#initialization-script)

- To verify Bluetooth function, follow the instruction at this [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Enabling-Built-in-Bluetooth-Module-and-a-GATT-server-application-on-Raspberry-Pi-3-B-Plus#verification)

## Python exmples using D-Bus

### Device Discovery

The provided script is a Python script for scanning Bluetooth devices, reporting device details as they are discovered.

```
#!/usr/bin/python3
#
# Scans for devices and reports details as they are
# Run from the command line with an integer argument which indicates the duration in ms for which scanning
# should be performed.
#
# Illustrates how a path is the unique identifier of a device and that all device properties are not
# necessarily available in all signals from BlueZ (hence reliance on the path identifier)

# Illustrates how InterfacesAdded reports newly encountered devices and PropertiesChanged reports changes
# to devices that BlueZ already knows about (usually from a previous scan)
#
# Illustrates how InterfacesRemoved reports that BlueZ regards a device as having "gone away"
# e.g. out of range
#
# Illustrates how the list of devices already known to BlueZ and which will therefore not be reported in InterfacesAdded signals may be obtained

from gi.repository import GLib

import bluetooth_utils
import bluetooth_constants
import dbus
import dbus.mainloop.glib
import sys
sys.path.insert(0, '.')

adapter_interface = None
mainloop = None
timer_id = None

devices = {}
managed_objects_found = 0

def list_devices_found():
    print("Full list of devices",len(devices),"discovered:")
    print("------------------------------")
    for path in devices:
        dev = devices[path]
        print(bluetooth_utils.dbus_to_python(dev['Address']))

def interfaces_added(path, interfaces):
    # interfaces is an array of dictionary entries
    if not bluetooth_constants.DEVICE_INTERFACE in interfaces:
        return
    device_properties = interfaces[bluetooth_constants.DEVICE_INTERFACE]
    if path not in devices:
        print("NEW path  :", path)
        devices[path] = device_properties
        dev = devices[path]
        if 'Address' in dev:
            print("NEW bdaddr: ", bluetooth_utils.dbus_to_python(dev['Address']))
        if 'Name' in dev:
            print("NEW name  : ", bluetooth_utils.dbus_to_python(dev['Name']))
        if 'RSSI' in dev:
            print("NEW RSSI  : ", bluetooth_utils.dbus_to_python(dev['RSSI']))
        print("------------------------------")

def interfaces_removed(path, interfaces):
    # interfaces is an array of dictionary strings in this signal
    if not bluetooth_constants.DEVICE_INTERFACE in interfaces:
        return
    if path in devices:
        dev = devices[path]
        if 'Address' in dev:
            print("DEL bdaddr: ", bluetooth_utils.dbus_to_python(dev['Address']))
        else:
            print("DEL path  : ", path)
            print("------------------------------")
        del devices[path]


def properties_changed(interface, changed, invalidated, path):
    if interface != bluetooth_constants.DEVICE_INTERFACE:
        return
    if path in devices:
        devices[path] = dict(devices[path].items())
        devices[path].update(changed.items())
    else:
        devices[path] = changed

    dev = devices[path]
    print("CHG path  :", path)
    if 'Address' in dev:
        print("CHG bdaddr: ", bluetooth_utils.dbus_to_python(dev['Address']))
    if 'Name' in dev:
        print("CHG name  : ", bluetooth_utils.dbus_to_python(dev['Name']))
    if 'RSSI' in dev:
        print("CHG RSSI  : ", bluetooth_utils.dbus_to_python(dev['RSSI']))
    print("------------------------------")

def get_known_devices(bus):
    global managed_objects_found
    object_manager = dbus.Interface(bus.get_object(bluetooth_constants.BLUEZ_SERVICE_NAME, "/"), bluetooth_constants.DBUS_OM_IFACE)
    managed_objects=object_manager.GetManagedObjects()

    for path, ifaces in managed_objects.items():
        for iface_name in ifaces:
            if iface_name == bluetooth_constants.DEVICE_INTERFACE:
                managed_objects_found += 1
                print("EXI path  : ", path)
                device_properties = ifaces[bluetooth_constants.DEVICE_INTERFACE]
                devices[path] = device_properties
                if 'Address' in device_properties:
                    print("EXI bdaddr: ", bluetooth_utils.dbus_to_python(device_properties['Address']))
                if 'Connected' in device_properties:
                    print("EXI cncted: ", bluetooth_utils.dbus_to_python(device_properties['Connected']))
                print("------------------------------")

def discovery_timeout():
    global adapter_interface
    global mainloop
    global timer_id
    GLib.source_remove(timer_id)
    mainloop.quit()
    adapter_interface.StopDiscovery()
    bus = dbus.SystemBus()
    bus.remove_signal_receiver(interfaces_added,"InterfacesAdded")
    bus.remove_signal_receiver(interfaces_added,"InterfacesRemoved")
    bus.remove_signal_receiver(properties_changed,"PropertiesChanged")
    list_devices_found()
    return True

def discover_devices(bus,timeout):
    global adapter_interface
    global mainloop
    global timer_id
    adapter_path = bluetooth_constants.BLUEZ_NAMESPACE + bluetooth_constants.ADAPTER_NAME

    # acquire the adapter interface so we can call its methods
    adapter_object = bus.get_object(bluetooth_constants.BLUEZ_SERVICE_NAME, adapter_path)
    adapter_interface=dbus.Interface(adapter_object, bluetooth_constants.ADAPTER_INTERFACE)

    # register signal handler functions so we can asynchronously report discovered devices

    # InterfacesAdded signal is emitted by BlueZ when an advertising packet from a device it doesn't
    # already know about is received
    bus.add_signal_receiver(interfaces_added,
            dbus_interface = bluetooth_constants.DBUS_OM_IFACE,
            signal_name = "InterfacesAdded")

    # InterfacesRemoved signal is emitted by BlueZ when a device "goes away"
    bus.add_signal_receiver(interfaces_removed,
            dbus_interface = bluetooth_constants.DBUS_OM_IFACE,
            signal_name = "InterfacesRemoved")

    # PropertiesChanged signal is emitted by BlueZ when something re: a device already encountered
    # changes e.g. the RSSI value
    bus.add_signal_receiver(properties_changed,
           dbus_interface = bluetooth_constants.DBUS_PROPERTIES,
            signal_name = "PropertiesChanged",
            path_keyword = "path")

    mainloop = GLib.MainLoop()
    timer_id = GLib.timeout_add(timeout, discovery_timeout)
    adapter_interface.StartDiscovery(byte_arrays=True)

    mainloop.run()

    device_list = devices.values()
    discovered_devices = []
    for device in device_list:
        dev = {}
        discovered_devices.append(dev)

    return discovered_devices

if (len(sys.argv) != 2):
    print("usage: python3 discover_devices.py [scantime (secs)]")
    sys.exit(1)

scantime = int(sys.argv[1]) * 1000

# dbus initialisation steps
dbus.mainloop.glib.DBusGMainLoop(set_as_default=True)
bus = dbus.SystemBus()

# ask for a list of devices already known to the BlueZ daemon
print("Listing devices already known to BlueZ:")
get_known_devices(bus)
print("Found ",managed_objects_found," managed device objects")
print("Scanning")
discover_devices(bus, scantime)

```

### Connect & Disconnect

The provided Python script demonstrates how to connect and disconnect from an external device using Bluetooth. The script takes a Bluetooth device address as a command-line argument and performs the connection and disconnection operations.

**NOTE: Before running this script run the discover device script.**

```
#!/usr/bin/python3
#
# Connects to a specified device
# Run from the command line with a bluetooth device address argument

import bluetooth_constants
import bluetooth_utils
import dbus
import sys
import time
sys.path.insert(0, '.')

bus = None
device_interface = None

def is_connected(device_proxy):
    global bus
    props_interface = dbus.Interface(device_proxy, bluetooth_constants.DBUS_PROPERTIES)
    connected = props_interface.Get(bluetooth_constants.DEVICE_INTERFACE,"Connected")
    return connected

def connect():
    global bus
    global device_interface
    try:
        device_interface.Connect()
    except Exception as e:
        print("Failed to connect")
        print(e.get_dbus_name())
        print(e.get_dbus_message())
        if ("UnknownObject" in e.get_dbus_name()):
            print("Try scanning first to resolve this problem")
        return bluetooth_constants.RESULT_EXCEPTION
    else:
        print("Connected OK")
        return bluetooth_constants.RESULT_OK

def disconnect():
    global bus
    global device_interface
    try:
        device_interface.Disconnect()
    except Exception as e:
        print("Failed to disconnect")
        print(e.get_dbus_name())
        print(e.get_dbus_message())
        return bluetooth_constants.RESULT_EXCEPTION
    else:
        print("Disconnected OK")
        return bluetooth_constants.RESULT_OK

if (len(sys.argv) != 2):
    print("usage: python3 connect_disconnect.py [bdaddr]")
    sys.exit(1)

bdaddr = sys.argv[1]
bus = dbus.SystemBus()
adapter_path = bluetooth_constants.BLUEZ_NAMESPACE + bluetooth_constants.ADAPTER_NAME
device_path = bluetooth_utils.device_address_to_path(bdaddr, adapter_path)
device_proxy = bus.get_object(bluetooth_constants.BLUEZ_SERVICE_NAME,device_path)
device_interface = dbus.Interface(device_proxy, bluetooth_constants.DEVICE_INTERFACE)

print(bool(is_connected(device_proxy)))

if is_connected(device_proxy):
    print("Sorry - something is already connected to device " + bdaddr)
    sys.exit(1)

print("Connecting to " + bdaddr)
connect()
time.sleep(5)
print("Disconnecting from " + bdaddr)
disconnect()
```

### Handle Notifications

This Python script utilizes the D-Bus and Bluetooth libraries to facilitate communication with a Bluetooth device. The script begins by importing the necessary modules and initializing variables. It then proceeds to discover nearby Bluetooth devices and their services through a scanning process. Once a target device is identified, the script establishes a connection with it. Notifications are set up for button state characteristics to receive updates. The script also handles various events and signals related to device discovery, property changes, and interface additions.

```
#!/usr/bin/python3

import random
import time
import signal
import sys
import dbus
import dbus.mainloop.glib
import bluetooth_utils
import bluetooth_constants

from gi.repository import GLib

sys.path.insert(0, '.')

bus = None
adapter_interface = None
device_interface = None
mainloop = None
timer_id = None

devices = {}

found_bs = False
found_bc = False
found_lc = False
bs_path = None
bc_path = None
lc_path = None

# Button state notification callback
def button_received(interface, changed, invalidated, path):
    if 'Value' in changed:
        button = bluetooth_utils.dbus_to_python(changed['Value'])
        print("Button State: " + str(button[0]))

# Enable notification for button state characteristics.
def start_notifications():
    global bc_path
    global bus

    char_proxy = bus.get_object(bluetooth_constants.BLUEZ_SERVICE_NAME, bc_path)
    char_interface = dbus.Interface(char_proxy, bluetooth_constants.GATT_CHARACTERISTIC_INTERFACE)
    bus.add_signal_receiver(button_received,
                            dbus_interface = bluetooth_constants.DBUS_PROPERTIES,
                            signal_name = "PropertiesChanged",
                            path = bc_path,
                            path_keyword = "path")
    try:
        print("Starting notifications")
        char_interface.StartNotify()
        print("Done starting notifications")
    except Exception as e:
        print("Failed to start temperature notifications")
        print(e.get_dbus_name())
        print(e.get_dbus_message())
        return bluetooth_constants.RESULT_EXCEPTION
    else:
        return bluetooth_constants.RESULT_OK

def service_discovery_completed():
    bus.remove_signal_receiver(sd_interfaces_added,"InterfacesAdded")
    bus.remove_signal_receiver(sd_properties_changed,"PropertiesChanged")
    start_notifications()

def sd_properties_changed(interface, changed, invalidated, path):
    global device_path

    if path != device_path:
        return
    if 'ServicesResolved' in changed:
        sr = bluetooth_utils.dbus_to_python(changed['ServicesResolved'])
        print("ServicesResolved  : ", sr)
        if sr == True:
            service_discovery_completed()

def sd_interfaces_added(path, interfaces):
    global found_bs
    global found_bc
    global found_lc
    global bs_path
    global bc_path
    global lc_path

    if bluetooth_constants.GATT_SERVICE_INTERFACE in interfaces:
        properties = interfaces[bluetooth_constants.GATT_SERVICE_INTERFACE]
        print("--------------------------------------------------------------------------------")
        print("SVC path   :", path)
        if 'UUID' in properties:
            uuid = properties['UUID']
            if uuid == bluetooth_constants.BUTTON_SVC_UUID:
                found_bs = True
                bs_path = path
            print("SVC UUID   : ", bluetooth_utils.dbus_to_python(uuid))
            print("SVC name   : ", bluetooth_utils.get_name_from_uuid(uuid))
        return
    if bluetooth_constants.GATT_CHARACTERISTIC_INTERFACE in interfaces:
        properties = interfaces[bluetooth_constants.GATT_CHARACTERISTIC_INTERFACE]
        print("  CHR path   :", path)
        if 'UUID' in properties:
            uuid = properties['UUID']
            if uuid == bluetooth_constants.BUTTON_CHR_UUID:
                found_bc = True
                bc_path = path
            elif uuid == bluetooth_constants.LED_CHR_UUID:
                found_lc = True
                lc_path = path
            print("  CHR UUID   : ", bluetooth_utils.dbus_to_python(uuid))
            print("  CHR name   : ", bluetooth_utils.get_name_from_uuid(uuid))
            flags  = ""
            for flag in properties['Flags']:
                flags = flags + flag + ","
            print("  CHR flags  : ", flags)
        return
    if bluetooth_constants.GATT_DESCRIPTOR_INTERFACE in interfaces:
        properties = interfaces[bluetooth_constants.GATT_DESCRIPTOR_INTERFACE]
        print("    DSC path   :", path)
        if 'UUID' in properties:
            uuid = properties['UUID']
            print("    DSC UUID   : ", bluetooth_utils.dbus_to_python(uuid))
            print("    DSC name   : ", bluetooth_utils.get_name_from_uuid(uuid))
        return

def connect():
    global device_interface

    try:
        device_interface.Connect()
    except Exception as e:
        print("Failed to connect")
        print(e.get_dbus_name())
        print(e.get_dbus_message())
        if ("UnknownObject" in e.get_dbus_name()):
            print("Try scanning first to resolve this problem")
        return bluetooth_constants.RESULT_EXCEPTION
    else:
        print("Connected OK")
        return bluetooth_constants.RESULT_OK

def is_connected(device_proxy):
    props_interface = dbus.Interface(device_proxy, bluetooth_constants.DBUS_PROPERTIES)
    connected = props_interface.Get(bluetooth_constants.DEVICE_INTERFACE,"Connected")
    return connected

def dd_interfaces_added(path, interfaces):
    # interfaces is an array of dictionary entries
    if not bluetooth_constants.DEVICE_INTERFACE in interfaces:
        return
    device_properties = interfaces[bluetooth_constants.DEVICE_INTERFACE]
    if path not in devices:
        devices[path] = device_properties
        dev = devices[path]

def dd_interfaces_removed(path, interfaces):
    # interfaces is an array of dictionary strings in this signal
    if not bluetooth_constants.DEVICE_INTERFACE in interfaces:
        return
    if path in devices:
        dev = devices[path]
        del devices[path]

def dd_properties_changed(interface, changed, invalidated, path):
    if interface != bluetooth_constants.DEVICE_INTERFACE:
        return
    if path in devices:
        devices[path] = dict(devices[path].items())
        devices[path].update(changed.items())
    else:
        devices[path] = changed
    dev = devices[path]

# we don't need the signals registered when device discovery
# timeout ends
def discovery_timeout():
    global adapter_interface
    global mainloop
    global timer_id

    GLib.source_remove(timer_id)
    mainloop.quit()
    adapter_interface.StopDiscovery()
    bus = dbus.SystemBus()
    bus.remove_signal_receiver(dd_interfaces_added,"InterfacesAdded")
    bus.remove_signal_receiver(dd_interfaces_added,"InterfacesRemoved")
    bus.remove_signal_receiver(dd_properties_changed,"PropertiesChanged")
    return True

# discover devices, characteristics and descriptor usineg
# d-bus signals (InterfacesAdded, InterfacesRemoved, and PropertiesChanged)
# and callback interface
def discover_devices(bus, timeout):
    global adapter_interface
    global mainloop
    global timer_id

    # acquire the adapter interface so we can call its methods
    adapter_object = bus.get_object(bluetooth_constants.BLUEZ_SERVICE_NAME, adapter_path)
    adapter_interface=dbus.Interface(adapter_object, bluetooth_constants.ADAPTER_INTERFACE)

    # register signal handler functions so we can asynchronously report discovered devices
    # InterfacesAdded signal is emitted by BlueZ when an advertising packet from a device it doesn't
    # already know about is received
    bus.add_signal_receiver(dd_interfaces_added,
            dbus_interface = bluetooth_constants.DBUS_OM_IFACE,
            signal_name = "InterfacesAdded")

    # InterfacesRemoved signal is emitted by BlueZ when a device "goes away"
    bus.add_signal_receiver(dd_interfaces_removed,
            dbus_interface = bluetooth_constants.DBUS_OM_IFACE,
            signal_name = "InterfacesRemoved")

    # PropertiesChanged signal is emitted by BlueZ when something re: a device already encountered
    # changes e.g. the RSSI value
    bus.add_signal_receiver(dd_properties_changed,
           dbus_interface = bluetooth_constants.DBUS_PROPERTIES,
            signal_name = "PropertiesChanged",
            path_keyword = "path")

    mainloop = GLib.MainLoop()
    timer_id = GLib.timeout_add(timeout, discovery_timeout)
    adapter_interface.StartDiscovery(byte_arrays=True)
    mainloop.run()

# disconnect from device and mqtt broker
# this is needed when we are running this script again to connect
# to the same device
def disconnect():
    global device_interface

    try:
        device_interface.Disconnect()
    except Exception as e:
        print("Failed to disconnect")
        print(e.get_dbus_name())
        print(e.get_dbus_message())
        return bluetooth_constants.RESULT_EXCEPTION
    else:
        print("Disconnected OK")
        return bluetooth_constants.RESULT_OK

# Disconnect from device and exit gracefully
def signal_handler(signal, frame):
    print("Disconnecting from " + bdaddr)
    disconnect()
    adapter_interface.RemoveDevice(device_path)
    sys.exit(0)

# read bluetooth device address to connect
if (len(sys.argv) != 2):
    print("usage: python3 client.py [bdaddr]")
    sys.exit(1)

bdaddr = sys.argv[1]

# install signal handler for Ctrl+C
signal.signal(signal.SIGINT, signal_handler)

# dbus initialisation
dbus.mainloop.glib.DBusGMainLoop(set_as_default=True)
bus = dbus.SystemBus()

adapter_path = bluetooth_constants.BLUEZ_NAMESPACE + bluetooth_constants.ADAPTER_NAME
print("adapter_path: " + adapter_path)

device_path = bluetooth_utils.device_address_to_path(bdaddr, adapter_path)
print("device_path:  " + device_path)

device_proxy = bus.get_object(bluetooth_constants.BLUEZ_SERVICE_NAME, device_path)
device_interface = dbus.Interface(device_proxy, bluetooth_constants.DEVICE_INTERFACE)

# before connecting to the device, bluez daemon must scan
# near-by devices and discover its services
print("Scanning")
discover_devices(bus, 1 * 1000)

if is_connected(device_proxy) == False:
    connect()

print("Discovering services")
bus.add_signal_receiver(sd_interfaces_added,
        dbus_interface = bluetooth_constants.DBUS_OM_IFACE,
        signal_name = "InterfacesAdded")

bus.add_signal_receiver(sd_properties_changed,
        dbus_interface = bluetooth_constants.DBUS_PROPERTIES,
        signal_name = "PropertiesChanged",
        path_keyword = "path")

mainloop.run()
```

## Appendix

`bluetooth_constants.py`

```
#!/usr/bin/python3

# This file contains all the constants needed for this project

ADAPTER_NAME = "hci0"
BLUEZ_SERVICE_NAME = "org.bluez"
BLUEZ_NAMESPACE = "/org/bluez/"
DBUS_PROPERTIES="org.freedesktop.DBus.Properties"
DBUS_OM_IFACE = 'org.freedesktop.DBus.ObjectManager'
ADAPTER_INTERFACE = BLUEZ_SERVICE_NAME + ".Adapter1"
DEVICE_INTERFACE = BLUEZ_SERVICE_NAME + ".Device1"
GATT_MANAGER_INTERFACE = BLUEZ_SERVICE_NAME + ".GattManager1"
GATT_SERVICE_INTERFACE = BLUEZ_SERVICE_NAME + ".GattService1"
GATT_CHARACTERISTIC_INTERFACE = BLUEZ_SERVICE_NAME + ".GattCharacteristic1"
GATT_DESCRIPTOR_INTERFACE = BLUEZ_SERVICE_NAME + ".GattDescriptor1"

RESULT_OK = 0
RESULT_ERR = 1
RESULT_ERR_NOT_CONNECTED = 2
RESULT_ERR_NOT_SUPPORTED = 3
RESULT_ERR_SERVICES_NOT_RESOLVED = 4
RESULT_ERR_WRONG_STATE = 5
RESULT_ERR_ACCESS_DENIED = 6
RESULT_EXCEPTION = 7
RESULT_ERR_BAD_ARGS = 8
RESULT_ERR_NOT_FOUND = 9
```

`bluetooth_utils.py`
```
#!/usr/bin/python3
import dbus
import sys
from sys import stdin, stdout
sys.path.insert(0, '.')
import bluetooth_constants

def byteArrayToHexString(bytes):
    hex_string = ""
    for byte in bytes:
        hex_byte = '%02X' % byte
        hex_string = hex_string + hex_byte
    return hex_string

def dbus_to_python(data):
    if isinstance(data, dbus.String):
        data = str(data)
    if isinstance(data, dbus.ObjectPath):
        data = str(data)
    elif isinstance(data, dbus.Boolean):
        data = bool(data)
    elif isinstance(data, dbus.Int64):
        data = int(data)
    elif isinstance(data, dbus.Int32):
        data = int(data)
    elif isinstance(data, dbus.Int16):
        data = int(data)
    elif isinstance(data, dbus.UInt16):
        data = int(data)
    elif isinstance(data, dbus.Byte):
        data = int(data)
    elif isinstance(data, dbus.Double):
        data = float(data)
    elif isinstance(data, dbus.Array):
        data = [dbus_to_python(value) for value in data]
    elif isinstance(data, dbus.Dictionary):
        new_data = dict()
        for key in data.keys():
            new_data[key] = dbus_to_python(data[key])
        data = new_data
    return data

def device_address_to_path(bdaddr, adapter_path):
    # e.g.convert 12:34:44:00:66:D5 on adapter hci0 to /org/bluez/hci0/dev_12_34_44_00_66_D5
    path = adapter_path + "/dev_" + bdaddr.replace(":","_")
    return path

def get_name_from_uuid(uuid):
    if uuid in bluetooth_constants.UUID_NAMES:
        return bluetooth_constants.UUID_NAMES[uuid]
    else:
        return "Unknown"

def text_to_ascii_array(text):
    ascii_values = []
    for character in text:
        ascii_values.append(ord(character))
    return ascii_values

def print_properties(props):
    # dbus.Dictionary({dbus.String('SupportedInstances'): dbus.Byte(4, variant_level=1), dbus.String('ActiveInstances'): dbus.Byte(1, variant_level=1)}, signature=dbus.Signature('sv'))
    for key in props:
        print(key+"="+str(props[key]))
```

