
You can run a "guest" operating system using Oracle VM Virtualbox

1. Install https://www.virtualbox.org/wiki/Downloads

2. Download the OS you want to run inside Virtualbox, for example Ubuntu from https://ubuntu.com/download/desktop The download is an iso file of ~2.5GB

3. In VirtualBox, click on "New" to create your guest OS. Follow the prompts, stick to the defaults if unsure, but make sure you give at least 4GB of memory to the guest OS, more if you have 16 or 32GB memory available on the host computer. Name this new image "ubuntu64", type "Linux", version "Ubuntu (64-bit)"

4. In VirtualBox, under Settings > General > Advanced for the guest OS, select "Shared Clipboard" to be "bidirectional" so you can copy-paste between host OS and guest OS.

5. In VirtualBox, click on "Start". The first time you start, it will ask for the installation image. Point it to the ISO file you downloaded and install the guest operating system.

6. You might have to play around with "mouse capture" and screen size.

7. Under "Show Applications" in Ubuntu, choose terminal to start a linux terminal

8. In terminal, use "sudo snap install --classic code" to install Visual Studio Code. You can type "code" in terminal to run Visual Studio Code.

9. Follow directions on https://www.sublimetext.com/docs/3/linux_repositories.html to install "sublime text" (another good IDE for programming). You will use "apt" instructions to install sublime. 

10. When you are done "Power Off" the guest OS, using the top-right menu option.

11. You might also have to play with the display settings in VirtualBox > Settings Display as well as under Ubuntu display.

<img src="files/ubuntu-in-virtualbox.jpg" alt="Ubuntu Screenshot">