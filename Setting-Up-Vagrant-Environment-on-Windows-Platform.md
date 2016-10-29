<div style="font-family: Arial,Verdana,Calibri,'Times New Roman','Courier New'">
<h1>Introduction</h1>

<p>Vagrant designed to run through multiple platforms including currently Mac OS X, Microsoft Windows, Debian, Ubuntu, CentOS, RedHat and Fedora, in this document we will handle how to configure and run virtual development environment through Vagrant from scratch to up and running, on Windows environments.</p>

<h1>Windows Environment</h1>

<p>To configure Vagrant inside Windows environment, we should to follow the following sections</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Installing Vagrant</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Installing Oracle VirtualBox</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Installing CMDER</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create Vagrant Machine Folders</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Installing Precise32 Box</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Creating New Virtual Machine</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Downloading Virtual Machine Configuration Script Shell</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Configuring Settings for Virtual Machine</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Running the Virtual Machine</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Connecting to the Virtual Machine</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Running the Virtual Machine Configuration Script Shell</p>

<p>·&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Suspending and Shutting Down Virtual Machine</p>


<h1>Installing Vagrant</h1>

<p>First thing, you need to download vagrant setup from <a href="http://www.vagrantup.com/downloads.html">http://www.vagrantup.com/downloads.html</a>, and then run it.</p>

<p>Setup wizard is straightforward, just it will ask to accept license agreement and the path to install, as you will need to use command line, please choose short path as you can, for example in our case, we will use “D:\Vagrant”, it might ask you to restart at the end of setup.</p>

<h1>Installing Oracle VirtualBox</h1>

<p>You need now to download VirtualBox, use the following link to download the latest release of VirtualBox <a href="https://www.virtualbox.org/wiki/Downloads">https://www.virtualbox.org/wiki/Downloads</a></p>

<p>The setup here is some longer but if you just click “Next” without any changes, it will be fine.</p>

<h1>Installing CMDER</h1>

<p>By default windows platform is not equipped with ssh client, there are many ssh client applications, we will use a portable console emulator for windows called CMDER, it has many built-in functionalities in an easy way to deal with.</p>

<p>To download full version of CMDER, use the following link <a href="http://bliker.github.io/cmder">http://bliker.github.io/cmder</a>, you will find download link in the download section at the middle of the home page approximately.</p>

<p>After that just unzip the downloaded file and run Cmder.exe from unzipped folder.</p>

<p>Please note that you should to configure “User Access Control (UAC)” to give proper permissions for CMDER, these configurations are out of our scope, if you are not familiar with this level of configurations, just disable it, you can find how to configure “User Access Control (UAC)” over Internet.</p>

<p>In Windows 7 and up, you should follow the following sequence:</p>

<p>Go to Control Panel -&gt; System and Security -&gt; Change User Access Control Settings</p>

<p>Move the slider down to “Never Notify”</p>

<p>Restart might be required</p>

<p>From now on, we will use CMDER to continue installation steps, so run it from now and be ready</p>

<h1>Create Vagrant Machine Folders</h1>

<p>Folders could be created based on your choice; in our case, we will create the following folders in drive “D”:</p>

<p>Vagrant -&gt; Projects -&gt; VM_169.x</p>

<p>Of course you can choose your own path, remember that we installed vagrant on “D:\Vagrant”.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\<br />
&#955; <b>cd Vagrant</b><br />
<br />
D:\Vagrant<br />
&#955; <b>mkdir</b><b> Projects</b><br />
<br />
D:\Vagrant<br />
&#955; <b>mkdir</b><b> Projects\VM_169.x</b><br />
<br />
D:\Vagrant<br />
&#955; <b>cd Projects\VM_169.x</b><br />
<br />
D:\Vagrant\Projects\VM_169.x <br />
&#955;<br />
</td>
</tr>
</table>

<h1>Installing Precise32 Box</h1>

<p>Vagrant provides many ready-made boxes, in our case; we will use the ready-made box called precise32, we need to download and install precise32 box in our vagrant installation.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant box add precise32 http://files.vagrantup.com/precise32.box --provider virtualbox</b><br />
Downloading or copying the box...<br />
Extracting box...te: 5410k/s, Estimated time remaining: --:--:--)<br />
Successfully added box 'precise32' with provider 'virtualbox'!<br />
</td>
</tr>
</table>

<p>To validate our installation, we should to check the list of installed boxes:</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant box list</b><br />
precise32 (virtualbox)<br />
</td>
</tr>
</table>

<h1>Creating New Virtual Machine</h1>

<p>We should initialize new virtual machine for our usage based on the precise32 box we installed earlier, from the folder already created for this virtual machine VM_169.x, we should initialize the virtual machine there.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant init precise32</b><br />
A `Vagrantfile` has been placed in this directory. You are now<br />
ready to `vagrant up` your first virtual environment! Please read<br />
the comments in the Vagrantfile as well as documentation on<br />
`vagrantup.com` for more information on using Vagrant.<br />
<br />
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>ls</b><br />
Vagrantfile<br />
</td>
</tr>
</table>

<p>Initializing virtual machine here means vagrant will create new vagrant file in this folder called Vagrantfile, this file will contain any custom settings you want to add on the virtual machine like amount of memory, networking, shared folders, settings … Anything specified here will override the defaults.</p>

<h1>Downloading Virtual Machine Configuration Script Shell</h1>

<p>We need to download this file to execute it inside the newly created virtual machine, currently we have file version configure-image-0.10.3.sh, and we will download it directly inside the virtual machine’s folder inside the host so it will be already shared inside our guest virtual machine.</p>

<p>We can download it through Internet  browser manually, or through bitsadmin.exe, please note that bitsadmin.exe is not available in some editions of windows, should be installed manually in some windows versions, like XP.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>bitsadmin.exe /transfer &quot;Job&quot; https://raw.github.com/saasbook/courseware/master/vm-setup/configure-image-0.10.3.sh D:\Vagrant\Projects\VM_169.x\configure-image-0.10.3.sh</b><br />
</td>
</tr>
</table>

<h1>Configuring Settings for Virtual Machine</h1>

<p>Before running the virtual machine we need to modify some settings as listed below, in the root folder for newly created virtual machine D:\Vagrant\Projects\VM_169.x, we need to edit the newly created Vagrantfile through NotePad.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>NotePad</b><b> Vagrantfile</b><br />
</td>
</tr>
</table>

<p>We can add our custom settings at any line after line 8 which end by “do |config|”.</p>

<p>We need to add custom settings for shared folders functionality, we need to share the virtual machine’s home folder to appear as “vagrant” folder in the virtual machine, to enable that we should to add just the following line with empty lines before and after then save and close.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
# -*- mode: ruby -*-<br />
# vi: set ft=ruby :<br />
<br />
# Vagrantfile API/syntax version. Don't touch unless you know what you're doing!<br />
VAGRANTFILE_API_VERSION = &quot;2&quot;<br />
<br />
Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|<br />
<br />
<b>config.vm.synced_folder</b><b>&quot;D:\\vagrant\\Projects\\VM_169.x\\&quot;, &quot;/vagrant&quot;</b><br />
<br />
# All Vagrant configuration is done here. The most common configuration<br />
# options are documented and commented below. For a complete reference,<br />
# please see the online documentation at vagrantup.com.<b></b><br />
</td>
</tr>
</table>

<h1>Running the Virtual Machine</h1>

<p>Now is the time to run the created virtual machine for first time.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant up</b><br />
Bringing machine 'default' up with 'virtualbox' provider...<br />
[default] Clearing any previously set forwarded ports...<br />
[default] Clearing any previously set network interfaces...<br />
[default] Preparing network interfaces based on configuration...<br />
[default] Forwarding ports...<br />
[default] -- 22 =&gt; 2222 (adapter 1)<br />
[default] Booting VM...<br />
[default] Waiting for machine to boot. This may take a few minutes...<br />
<b>DL is deprecated, please use Fiddle</b><br />
[default] Machine booted and ready!<br />
[default] The guest additions on this VM do not match the installed version of<br />
VirtualBox! In most cases this is fine, but in rare cases it can<br />
prevent things such as shared folders from working properly. If you see<br />
shared folder errors, please make sure the guest additions within the<br />
virtual machine match the version of VirtualBox you have installed on<br />
your host and reload your VM.<br />
<br />
Guest Additions Version: 4.2.0 r80737<br />
VirtualBox Version: 4.3<br />
[default] Configuring and enabling network interfaces...<br />
[default] Mounting shared folders...<br />
[default] -- /vagrant<br />
[default] VM already provisioned. Run `vagrant provision` or use`--provision` t<br />
o force it<br />
</td>
</tr>
</table>

<p>You may face some errors because of VirtualBox with windows, no problem just re-run the command again after few seconds, sometimes you need to open VirtualBox and close it, worst case restart your PC or re-install VirtualBox and Vagrant, when you run the virtual machine you could face like the following at the end of log above, also don’t worry, your virtual machine is running and you connect to it now.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
DL is deprecated, please use Fiddle<br />
The guest machine entered an invalid state while waiting for it<br />
to boot. Valid states are 'starting, running'. The machine is in the<br />
'unknown' state. Please verify everything is configured<br />
properly and try again.<br />
<br />
If the provider you're using has a GUI that comes with it,<br />
it is often helpful to open that and watch the machine, since the<br />
GUI often has more helpful error messages than Vagrant can retrieve.<br />
For example, if you're using VirtualBox, run `vagrant up` while the<br />
VirtualBox GUI is open.<br />
</td>
</tr>
</table>

<p>This could cause sometimes because of timeout, anyway just wait one minute and type the following command to check your virtual machine, else you can start connecting to it now as explained in next step.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant status</b><br />
Current machine states:<br />
<br />
<b>defaultrunning (virtualbox)</b><br />
<br />
The VM is running. To stop this VM, you can run `vagrant halt` to<br />
shut it down forcefully, or you can run `vagrant suspend` to simply<br />
suspend the virtual machine. In either case, to restart it again,<br />
simply run `vagrant up`.<br />
</td>
</tr>
</table>

<h1>Connecting to the Virtual Machine</h1>

<p>Let us start to use our new virtual machine, first we need to connect through ssh in a single step</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant ssh</b><br />
Welcome to Ubuntu 12.04 LTS (GNU/Linux 3.2.0-23-generic-pae i686)<br />
<br />
* Documentation:https://help.ubuntu.com/<br />
Welcome to your Vagrant-built virtual machine.<br />
Last login: Fri Sep 14 06:22:31 2012 from 10.0.2.2<br />
vagrant@precise32:~$<br />
</td>
</tr>
</table>

<p>To close ssh just type exit as below, you might to type it twice</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
vagrant@precise32:~$ <b>exit</b><br />
logout<br />
There are stopped jobs.<br />
vagrant@precise32:~$ <b>exit</b><br />
logout<br />
Connection to 127.0.0.1 closed.<br />
<br />
D:\Vagrant\Projects\VM_169.x<br />
&#955;<br />
</td>
</tr>
</table>

<h1>Running the Virtual Machine Configuration Script Shell</h1>

<p>We need to configure virtual machine to make it ready for course work; this will be through running the configuration script inside the newly created virtual machine, it will just ask you about your account’s password to be used during configuration and just wait to finish, it will take some time to finish.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
vagrant@precise32:~$ <b>/vagrant/configure-image-0.10.3.sh</b><br />
Enter password to be used for sudocommands:<b>vagrant</b><br />
</td>
</tr>
</table>

<h1>Suspending and Shutting Down Virtual Machine</h1>

<p>After you finish your working, you need either to suspend and resume your virtual machine or turn it off; you can use one of the following commands upon your choice.</p>

<table style="font-family:'Courier New';font-size:small;padding:5px 100px 5px 5px;border:1px solid black">
<tr>
<td>
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant suspend</b><br />
<b></b><br />
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant resume</b><br />
<br />
D:\Vagrant\Projects\VM_169.x<br />
&#955; <b>vagrant halt</b><br />
</td>
</tr>
</table>

</div>