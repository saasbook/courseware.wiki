This option is not as easy or quick to setup as Cloud9, but allows you to work when you are disconnected from the Internet.

# Setup

0. Install the free [VirtualBox hypervisor](http://virtualbox.org) (runs on Intel-based Windows and Mac computers)

0. Download the VM image (zipped .vdi file) [saasbook-0.10.3.1.zip](http://dekr0bcnl4w2b.cloudfront.net/saasbook-0.10.3.1.zip). The image is large and may take a long time to download. If you encounter problems unzipping the VM on older operating systems, [7zip](http://www.7-zip.org/download.html) is a free unzip program. 

0. Run VirtualBox and click the New button to create a new VM. When the VM Wizard appears, select the following options: 
    * operating system: Linux 
    * version: Ubuntu 
    * RAM base memory: at least 1024 MB 
    * Select "Use existing hard disk" and choose the .vdi file you downloaded in step 2 

0. [This screencast](http://vimeo.com/34754478) explains how to set up, boot and log in to the VM. 

0. Make sure you have network access by opening the Firefox browser (icon located along left screen edge when VM is running) and visiting a popular site such as Google.com. Here is [troubleshooting information](https://help.ubuntu.com/community/VirtualBox/Networking) if you have networking issues. 

0. Highly recommended: enable Shared Folders and Copy/Paste, which allows you to view and edit files residing in the VM image using an editor on your host computer and to copy and paste text between the VM and your host computer:
    * In VirtualBox, choose Devices > Insert Guest Additions CD image… 
    * On the popup window click Run button, after that give the password (saasbook) and click on the Authenticate button. 
    * In VirtualBox, choose Devices > Shared Clipboard > Bidirectional - This will allow you to do copy and paste between your host computer and the virtual machine. However, if you’re copying from or pasting to a terminal window within the VM then you should use Ctrl+Shift-C, Ctrl+Shift-V instead of the more usual Ctrl-C and Ctrl-V 
Also the user 'saasbook' needs to be a memeber of the vbox users group which is achieved by entering 

sudo adduser saasbook vboxsf

**CS169.1x students (October 2015) Note:**      
The VM image is built using Rails 3.2.16, Ruby 1.9.3. To update, run the following scripts as root on the image:

`curl -sSL https://get.rvm.io | bash -s stable`      
`curl -fsSL c9setup.saasbook.info | bash --login && rvm use 2.2.2`

you might need to manually install some gems to resolve errors.

For example, if you get errors involving an inability to install debugger (1.6.6) you could carry out the following from inside the rails-intro directory. Note, gem update takes a long time. This error is discussed here http://stackoverflow.com/questions/23729416/an-error-occurred-while-installing-debugger-1-6-6

`rm Gemfile.lock`

`gem install debugger-ruby_core_source`

`gem update`  

`bundle install`


# Typical Workflow

When you're done with a work session in the VM, select Close from the VirtualBox Machine menu. You have three choices of what to do with your VM state. 

Save virtual machine state means the next time you resume, the VM will be exactly as you left it, like standby/resume on your host computer. 

Send shutdown signal will shut down the VM's (guest) OS in an orderly way; your changes will be saved, but the next time you restart the VM, any programs that were running in the VM will have been shut down. This is like using the shutdown command in the table of "useful VM commands" above. 

Power off is like pulling the plug on the VM, and there is a risk that some data may be lost. This option is not recommended except as a last resort if the other options don't work. This is like using the reboot -q command in the table below. 

## Note on Virtualbox networking

VirtualBox uses [network address translation (NAT)](http://en.wikipedia.org/wiki/Network_address_translation) by default, giving your VM a 10.0.0.* address that is routable from your host computer but not from the outside world. VirtualBox offers other networking options if this doesn't work in your setup. If your host computer is connected to the Internet, your VM will be too. However, if you suspend (sleep) your host computer and then wake it up on a different physical network (for example, sleep your computer at work, then travel home and wake it up there), you will need to restart the VM's networking subsystem or networking will appear to be broken. The table of useful VM commands below shows how to do this. If the network restart doesn't work, reboot your VM. 

Useful commands while working with the VM (The VM's root (administrator) password is saasbook - you will need to supply it when doing certain administration tasks, such as any command line that begins with sudo.)

* `sudo /etc/init.d networking restart` - Restart VM networking when host computer is suspended and then resumed on a different network
* `sudo /sbin/reboot` - Reboot VM gracefully 
* `sudo /sbin/reboot -q` - Reboot VM forcibly (if gracefully doesn't work) 
* `sudo /sbin/shutdown` - Shut down VM gracefully (add `-q` for forcefully, if gracefully doesn't work) 