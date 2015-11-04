# ubuntu/cleanboot.sh

On most Ubuntu installations you will get a long list of kernels in you Grub menu, because on every update of the Ubuntu-Kernel you get a new entry and the old entries are never cleaned up.
 
This script cleans this mess up. It removes all old kernels and updates the Grub menu.
This includes ALL old kernels, it only keeps the newest.
 
To discover which kernels are old it uses the creation-timestamp of the file. The starting point is determined through the kernel-version of the currently running kernel. So if you do a kernel update, please reboot before running this script. Otherwise it will not delete the old kernel, as it is the currently running kernel.
This script may be useful for other distributions (like debian) as well, but it only has been tested on Ubuntu and is explicitly written for the usage with Ubuntu Linux!

However, if you are sure on what you are doing, you can also run this script on other linux distributions as well.

***
 
*Update 2013-05-16*      
The script will now also delete the /lib/modules/$KERNELNAME directories for all kernels which are no longer existing in /boot
 
*Update 2013-10-03*     
Script now only deletes certain files if an old version was found
 
*Update 2013-10-09*      
Fixed file encoding, which has broken the whole script (damn windows line feed -.-)
Fixed bug which prevents old kernels and modules from being deleted (wrong variable checked)
Fixed old initrd files were not deleted
Added MintLinux to the supported OS list
Beautified the output a bit
Added check for BASH, you can still continue with another interpreter, but be warned: this script is for bash!
