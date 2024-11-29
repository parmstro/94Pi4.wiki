# Installing using a Manual Deployment

This method uses all of manual steps but gets you where you are going. It may be valuable to walk through this once to understand the process. If you think this isn't for you, jump right to the [Automating Deployment with Ansible](https://github.com/parmstro/94Pi4/wiki/Automating-Deployment-with-Ansible) page.

## NOTE: 

I am finding that I am not able to install RHEL 9.4 or later on RPi4, by the manual method or Grub2 EFI. The EFI stub fails to boot the kernel. I have upgraded a system all the way to RHEL 9.3+64k and the system boots fine. Running an dnf update succeeds, however, the system will not boot. I am trying to diagnose. 
Satellite kickstart of RHEL 9.2 succeeds.


## Deploying Red Hat Enterprise Linux Manually on RPi4
1. Log into your Red Hat Account on the [Red Hat Portal](https://access.redhat.com) and navigate to Downloads for [Red Hat Enterprise Linux for ARM 64](https://access.redhat.com/downloads/content/419/ver=/rhel---9/9.0/aarch64/product-software). Select and download the Red Hat Enterprise Linux 9 for ARM DVD ISO. Or you can alternately use the Boot ISO. Smaller. Faster to download and copy, then you pull all your bits from the cloud == latest and greatest.

Don't have an account? Simple. Sign up for your free Developer for Individuals subscription using your non-work email at the [Red Hat Developers](https://developers.redhat.com) site. This entitles you or your small business to run 16 instances of Red Hat Enterprise Linux in production. Free RHEL, can't beat that!

2. [Update the bootloader](https://github.com/parmstro/94Pi4/wiki/Update-the-bootloader) on your RPi using your favourite imaging tool and a spare MicroSD card.
3. [Create your OS MicroSD card](https://github.com/parmstro/94Pi4/wiki/Create-your-OS-MicroSD) with the latest UEFI Firmware (this process was tested with 1.33).
4. [Copy your RHEL 9 ISO to a USB](https://github.com/parmstro/94Pi4/wiki/Copy-the-ISO) stick of sufficient size using dd.
5. Put your OS MicroSD and your ISO USB stick in the Pi4 and boot it.
6. This should bring up the anaconda installer GUI. Select your installation options. Follow the prompts.
7. One prompt asks you to Register your system to the Red Hat Portal. Do this! It ensures you have the latest bits and dependencies.
8. When prompted to reboot, remove your USB stick and reboot.
9. Use the escape key to enter the system setup on boot. Remove the 3GB RAM limit. Set the system to boot from the MicroSD.
10. Reboot to RHEL 9 and Enjoy!

