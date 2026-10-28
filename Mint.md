Documentation on Linux Mint

Create custom Linux Mint install USB.

Add the following files to the standard Linux Mint Cinnamon USB stick:  
`/linuxmint.seed`  
`/post-install.sh`

Edit Grub configuration:  
`/boot/grub/grub.cfg`

The edited Grub configuration add a Linux Mint install option at the top of he menu, bypassing the need to boot into a live environment before running the install.  
linuxmint.seed will provide answers during the install, so the teacher does not need to babysit the install task.  
After the install Log in to the girlboss account and post-install.sh will start running.  
This script configures the wireless network, prompts to change the hostname of the computer, turns off the welcome screen for new accounts, and creates the student account.

Finally, it creates a crontab job that retrieves an ansible playbook from GitHub. This job runs at boot and every 30 minutes thereafter. **<-TODO**

