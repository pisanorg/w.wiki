
Most of the time you login to a linux machine via `ssh` and use text based console applications,
but linux machines also have a graphical interface, X Windows, that you can use for graphical applications
such a Chrome, Acrobat, xterm, Gimp, etc.

Running graphical applications remotely requires fast network connection. Most application will likely be laggy; certainly much less responsive then if you were actually sitting in front of the computer, so only use
graphical applications when you really need to.

## Option 1: In front of a linux machine

If you have installed linux on your own computer or are directly sitting in front of a linux machine, you automatically have access to the graphical interface. You don't have to do anything special.

## Option 2a: Using a Mac

1. Install XQuartz [https://www.xquartz.org/](https://www.xquartz.org/) which will require you to logout and log back in.

2. Connect to CSS Lab using `ssh -Y netid@csslabX.uwb.edu`. Make sure you are on the campus network or using Big-Ip Edge Client (Husky OnNet [https://itconnect.uw.edu/connect/uw-networks/about-husky-onnet/](https://itconnect.uw.edu/connect/uw-networks/about-husky-onnet/)) if you are off-campus. The `-Y` flag "Enables trusted X11 forwarding" which means that graphical applications opened from the `shell` will get forwarded and displayed on your desktop computer.

3. Try the "Test program" below to confirm you can use X-Windows applications.

## Option 2b: Using a Windows

Follow the instructions at [https://hpcf.umbc.edu/general-productivity/running-x-windows-programs-remotely/](https://hpcf.umbc.edu/general-productivity/running-x-windows-programs-remotely/). If they work please let me know (via form link below or email) so I can update this page.


## Test Program

A graphical program using `Tkinter` python package. You can use this to check if you can run graphical applications. Depends on `Tkinter` package being already installed.

You can also use `xterm` or `emacs` if they are installed.

```python
#!/usr/bin/env python2                                                                                 

import Tkinter
from Tkinter import Tk, Label, Button

class MyFirstGUI:
    def __init__(self, master):
        self.master = master
        master.title("A simple GUI")

        self.label = Label(master, text="This is our first GUI!")
        self.label.pack()

        self.greet_button = Button(master, text="Greet", command=self.greet)
        self.greet_button.pack()

        self.close_button = Button(master, text="Close", command=master.quit)
        self.close_button.pack()

    def greet(self):
        print("Greetings!")

root = Tk()
my_gui = MyFirstGUI(root)
root.mainloop()

```

