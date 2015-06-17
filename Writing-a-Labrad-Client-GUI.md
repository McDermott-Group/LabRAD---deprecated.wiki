In this tutorial, we will go over the process of making a python program with graphical controls, a plot to display data, and a LabRAD interface to control devices.  To serve as an example, I have taken a program I wrote to take DC measurements of a QPC and split it into parts to make it easy to see what I am doing.  

### Creation of the GUI
There are several python libraries that allow the creation of graphical user interfaces (GUIs), but the only one that comes with the python installation by default is Tkinter.  Basic documentation on the capabilities and available "widgets" can be found [here](http://effbot.org/tkinterbook/tkinter-index.htm).

Here is some basic code to make the GUI we want.

```python
# matplotlib, which includes pylab, is a library that basically imports the functionality of Matlab into python
# To have a plot from mpl display in a Tkinter window, we need to tell mpl to use Tkinter
import matplotlib as mpl
mpl.use('TkAgg')
import pylab
import Tkinter
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg, NavigationToolbar2TkAgg

class QPCDC(object):
    """Provides a GUI to measure the DC steps on a QPC"""
    
    def __init__(self,parent):
        """This class is called every time a class is created."""
        # We first save the parent window which is passed to this object, and then fill the window.
        self.parent = parent
        self.initializeWindow()
        
    def initializeWindow(self):
        """Creates the GUI."""
        root = self.parent # The parent window on which we will stick everything
        # set up window
        root.wm_title('QPC DC Measurement')
        root.title('QPC DC Measurement')
        w, h = root.winfo_screenwidth(), root.winfo_screenheight()
        root.geometry("%dx%d+0+0" % (w/2, 0.9*h)) # window will fill half the screen
        # comment box log
        self.log = Tkinter.Text(master=root, height=5)
        self.log.pack(side=Tkinter.TOP, fill=Tkinter.X)
        # plot of voltages
        self.fig = pylab.figure()
        self.ax = self.fig.add_subplot(111)
        self.ax.set_title('Realtime QPC Measurement')
        self.ax.set_xlabel('$V_{gate}$ [V]') # LaTeX works with $
        self.ax.set_ylabel('Output Voltage [V]')
        self.graph, = self.ax.plot([],[])
        self.canvas = FigureCanvasTkAgg(self.fig, master=root)
        self.canvas.show()
        self.canvas.get_tk_widget().pack(side=Tkinter.TOP, fill=Tkinter.BOTH, expand=1)
        # temp plot toolbar at bottom
        self.toolbar = NavigationToolbar2TkAgg( self.canvas, root )
        self.toolbar.update()
        # self.toolbar.pack(side=Tkinter.BOTTOM, fill=Tkinter.X)
        self.canvas._tkcanvas.pack(side=Tkinter.TOP, fill=Tkinter.BOTH, expand=1)
        
        # shows settings
        # to group all these controls onto one line, we make a new frame
        settingsFrame = Tkinter.Frame(root)
        settingsFrame.pack(side=Tkinter.TOP)
        self.startV = Tkinter.DoubleVar()
        self.stopV = Tkinter.DoubleVar()
        self.nPoints = Tkinter.IntVar()
        Tkinter.Label(settingsFrame, text="Range: -").pack(side=Tkinter.LEFT)
        Tkinter.Entry(settingsFrame, textvariable=self.startV).pack(side=Tkinter.LEFT)
        Tkinter.Label(settingsFrame, text=" to -").pack(side=Tkinter.LEFT)
        Tkinter.Entry(settingsFrame, textvariable=self.stopV).pack(side=Tkinter.LEFT)
        Tkinter.Label(settingsFrame, text="V with ").pack(side=Tkinter.LEFT)
        Tkinter.Entry(settingsFrame, textvariable=self.nPoints).pack(side=Tkinter.LEFT)
        Tkinter.Label(settingsFrame, text="points").pack(side=Tkinter.LEFT)
        self.startDataTakingButton = Tkinter.Button(settingsFrame, text='Go!', command=self.takeData)
        self.startDataTakingButton.pack(side=Tkinter.LEFT)
        self.saveButton = Tkinter.Button(settingsFrame, text='Save', command=self.save)
        self.saveButton.pack(side=Tkinter.LEFT)
        
        # this just makes it so the plot fills more of the space, and the title is not cut off
        self.fig.tight_layout()
        
        root.protocol("WM_DELETE_WINDOW", self._quit) #X BUTTON
        
    # these methods are called by the buttons and need to be here or errors will be thrown
    def stopTakingData(self):
    	pass
    def takeData(self):
    	pass
    def save(self):
    	pass
    def _quit(self):
        """ called when the window is closed."""
        self.parent.quit()     # stops mainloop
        self.parent.destroy()  # this is necessary on Windows to prevent
                               # Fatal Python Error: PyEval_RestoreThread: NULL tstate
        
if __name__ == "__main__":
    mstr = Tkinter.Tk() # main window instance
    app = QPCDC(mstr)
    mstr.mainloop() # starts the program loop, so buttons can be pressed, etc.
```

### Introduction to LabRAD
LabRAD stands for Laboratory Rapid Application Development, and was created in the Martinis Group at UCSB.  Chapter 7 of [Markus Ansmann's Thesis](http://web.physics.ucsb.edu/~martinisgroup/theses/Ansmann2009.pdf) gives a good introduction of Labrad, its purpose and benefits, and its inner workings.  At its most basic, Labrad consists of the **labrad manager**, which manages all connections, the **registry**, and a whole bunch of **servers**.  Servers are simply pieces of code that serve some purpose, and connect to the labrad manager to share their functionality.  For example, we might make a server that interacts with a specific model of a diode temperature monitor through GPIB.    Then we might make a TempMaster server that keeps track of all our different models of temperature monitors, and uses them to record the temperature over time.  In this way, if we get a new brand of temperature monitor, we can write a new server to operate it, and point the TempMaster server to use the new model instead of the old one.  When the TempMaster goes to record the temperature for each device, it will send a message to the labrad manager asking it to ping the temperature taking methods of the different temperature monitor device servers, which will in turn issue their appropriate GPIB commands to the actual instruments.  You can begin to see how modular Labrad is, and how easy it is to write a server that many people can then go use without knowing anything about the code behind it.

The methods/functions which can be called by other servers are called **settings**.  Settings have an ID number, as well as a name, and are declared in a class as a normal python function preceded by a decorator (the thing with the @ symbol).  This decorator declares this id and name, followed by definitions of the type for variables that will be passed and the return.  This is in the form of `varName='<type>'`, where `<type>` can be found in the thesis linked above.  This type can include units by using `[<unit>]`.
```python
from labrad.server import setting
@setting(210, "Example Setting Name", foo1='s', foo2='v[V]', returns='s')
    def setting1(self, c, foo1, foo2=9):
        c['foo2'] = foo2
        return foo1+str(foo2['V'])
```
This setting can later be called with a function created from the lower case name, like so:

```python
myStr = cxn.server_name.example_setting_name('some string',12)
```

Not all servers have settings.  Servers without settings are called **clients**.  The control software we are building, for example, is a client.  It cannot be controlled from other servers.

You might notice that in the setting above, `c` is listed as one of the variables passed to the function, but when we called the function, we did not pass anything for `c`.  This brings us to **contexts**.  Contexts are automatically added to any setting request, and identify where the command is coming from.  The details of contexts are outlined in the thesis, but the key point is they allow a server to remember different things for different servers that connect to them.  For example, if we use a server that controls all power supplies of a certain model, but we have several of these power supplies connected, we may want to remember which power supply to control based on who asks to change the voltage.  Many servers have a `select_device(addr)` setting that allows a server "in a given context" to select a specific power supply, or other device.  From then on, whenever that server is contacted in that context, it will operate on only that device.  Remembering these is easy in code.  Each context is passed as `c`, and is a dictionary into which you can store whatever you need, as seen above.

contexts
connect to labrad manager
   for clients
   for servers
more about writing each


```python
from twisted.internet.defer import inlineCallbacks, returnValue
@inlineCallbacks
    def refreshDevices(self):
```


There are some special servers that have already been created to make things easy:

**gpib_server.py** 

**gpib_device_manager.py**

**SIM900_server.py**

**labradnode**

**Explorer**

**Registry Editor**

### Adding Labrad to our client