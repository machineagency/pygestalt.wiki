# Setup

Create udev rules for the RS485 FTDI Cable so we don't need to run **sudo** to talk to /dev/tty* ports

```
SUBSYSTEMS=="usb", KERNEL=="ttyUSB*", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", MODE="0666", SYMLINK+="ftdi"
```
Save them in **/etc/udev/rules.d** with a valid name. (I chose 10-ftdi.rules)

If the cable is already plugged in, reload udev rules from the terminal:

```
sudo udevadm trigger[ 6530.546278] usb 1-1.3: rejected 1 configuration due to insufficient available bus power
```

Create a python environment for this project:

```
conda create -n gestalt python=2.7
```

Enter it:

```
conda activate gestalt
```

Install pyserial within this environment:

```
pip install pyserial
```

Plug in your nodes, and you're ready to run!

## Bugs?

If your pc does not detect the cable, check to make sure that the usb hub is sufficiently powered.

If **lsusb** shows the following result:
```
[ 6530.546278] usb 1-1.3: rejected 1 configuration due to insufficient available bus power
```
You may need to get an externally-powered usb hub.