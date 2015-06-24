The new ADR control software needs a few extra steps to open, for the reasons to follow.

1. Make sure the **labrad manager** is open and running. If not, open it. If the manager didn't start automatically, click the little triangle in the left upper conner to start it.
2. Make sure the **labrad node** is running.  This allows for the automatic opening of all necessary servers to operate the ADR without you having to click on each one.  To open it, type ```twistd.py -n labradnode``` into a CMD window, or simply double click the startLabradNode.bat file in the Labrad folder.
3. Open Labrad/Servers/ADR/**ADRServer**.py.  This is the program that does all the actual work.  It will start all the necessary servers automatically, log the temperatures, and control the ADR.
4. (Optional) Open Labrad/Servers/ADR/**ADRClient**.py.  This opens a GUI for controlling the server opened in step 3.  This is not necessary, in case you want to control it using your own software, say, for controlling the temperature externally while taking data.

In the Labrad/Servers/ADR folder there is also a tempLogPlotter folder.  If you double click on the executable in this folder, you can easily view the temperature logs from past runs.