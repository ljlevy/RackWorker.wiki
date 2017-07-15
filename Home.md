Welcome to the RackWorker wiki!

# Introduction:

Sometimes you need to control devices remotely (compilation, tests ...).
To do this, you must be able to reboot them remotely, determine their IP address, if dynamic, and do additional processing (installations, launch tests ...).

This is what these scripts written in python allow you to do.

![overwiew](http://mathwebs.com/MathProgramming/WorkerCI/rack_management.jpg)


# Overview:

Script WorkerBootInstall.py reboots a device connected to a MRP power supply and serial Device,
  listen for data received, copy the boot log and wait for a specific boot sequence.

IP address of the device is dynamic, so it needs to get it at each reboot by reading the sequence boot log
and activating DHCP.
  - LOG_DIR is the name of the directory built to set all log files.
  - boot sequence is saved into BOOT_LOG_FILE file
  - IP dynamic address is saved into IP_FILE file a get by by a awk command

After reboot, and activating DHCP, IP is avialable.
Then a setup.sh script is called for a post treatment (ipk install ...) and logs are saved into a SETUP_LOG file.

# Usage: 
python WorkerBootInstall.py  --platform "ref-platform1" --nfs_server "NFS_SERVER" --ipk_url "IPK_URL"

