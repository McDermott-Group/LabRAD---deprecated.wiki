![Screenshot](https://raw.githubusercontent.com/roboguy222/McDermott-Group/master/wiki/QPC_DC_pic.png)
In this tutorial, we will go over the process of making a python program with graphical controls, a plot to display data, and a LabRAD interface to control devices.  To serve as an example, I have taken a program I wrote to take DC measurements of a QPC and split it into parts to make it easy to see what I am doing.  

## Creation of the GUI
There are several python libraries that allow the creation of graphical user interfaces (GUIs), but the only one that comes with the python installation by default is Tkinter.  Basic documentation on the capabilities and available "widgets" can be found [here](http://effbot.org/tkinterbook/tkinter-index.htm).

Here is some basic code to make the GUI we want.

```python
# matplotlib, which includes pylab, is a library that basically imports the functionality of Matlab into python
# To have a plot from mpl display in a Tkinter window, we need to tell mpl to use Tkinter
# numpy is a fast (matrix) math toolbox for python, and will be used later
import matplotlib as mpl
mpl.use('TkAgg')
import pylab, numpy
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
        self.startDataTaking.configure(text='Go!', command=self.takeData) # change the button to 'Go!'
    def takeData(self):
        self.startDataTaking.configure(text='Stop', command=self.stopTakingData) # change the button to 'Stop'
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

The above code was separated from any real functionality so as to easily see how to create a GUI app using Tkinter.  To add some basic functionality to our app, we will want to add some content to each function:

```python
import datetime, time
```
```python
    def stopTakingData(self):
        self.startDataTaking.configure(text='Go!', command=self.takeData)
        self.takingData = False
```
```python
    def takeData(self):
        self.startDataTaking.configure(text='Stop', command=self.stopTakingData)
        self.takingData = True
        start = -1*self.startV.get()
        stop = -1*self.stopV.get()
        print 'taking data', start, stop
        for v in numpy.arange(start,stop,-(self.stopV.get()-self.startV.get())/max(self.nPoints.get(),1)):
            if self.takingData == False: break
            self.voltageSource.voltage(v) # set the bias voltage source voltage
            Vout = v # for now, we will just plot a straight line
            self.graph.set_xdata(numpy.append(self.graph.get_xdata(),v))
            self.graph.set_ydata(numpy.append(self.graph.get_ydata(),Vout))
            if self.toolbar._active == 'HOME' or self.toolbar._active == None:
                self.ax.set_xlim(stop,start)
                self.ax.relim() # recalculate the data limits
            self.ax.autoscale(axis='y') # autscale the y-axis
            #draw
            self.canvas.draw()
            # wait for one second and then go on to the next one
            # (maybe it takes a second for the voltage to stabilize)
            time.sleep( 1 )
        self.startDataTaking.configure(text='Go!', command=self.takeData)
        self.takingData = False
        print 'finished'
```
```python
    def save(self):
    	with open(FILEPATH,'w') as f:
			saveText = self.log.get(1.0,Tkinter.END)
			saveText += dt.strftime('\ndata taking started: %m/%d/%y %H:%M:%S\n')
			f.write(saveText)
			for i in range(len(self.graph.get_xdata())):
    			f.write(str(self.graph.get_xdata()[i])+'\t'+str(self.graph.get_ydata()[i]))
```
Notice we have a `time.sleep(1)` in a for loop.  During the time this for loop is executing, the programs controls will be unavailable (and unresponsive).  To change this, we could remove the loop and have the function call itself every second using:
```python
self.parent.after(1000,self.takeData) # this uses ms instead of sec
```
Once we integrate Labrad, there will be a different way to do this.

## Introduction to LabRAD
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

You can find more information on the Martinis-Group GitHub wiki about writing labrad [servers](https://github.com/martinisgroup/pylabrad/wiki/Writing-Servers) and [clients](https://github.com/martinisgroup/pylabrad/wiki/Writing-clients).

One thing we have overlooked until this point is connecting to the labrad manager.  The simplest way to do this is with a single line of code (well, maybe 2):
```python
import labrad
cxn = labrad.connect()
```
You now have a connection object.  You can call settings on any server with
```python
cxn.server_name.option_name(args)
```
Most of the servers you write, however, will inherit from LabradServer (or GPIBManagedServer or another server that inherits, eventually, from LabradServer).  LabradServer manages the connection already, so trying to connect as above will throw an error.  Instead, the class you write will already have an instance of the connection named `self.client`, from which you can connect to labrad servers.  Note that these two methods will use different contexts.  One will run into errors if you try to use `labrad.connect()` inside a GUI with a reactor already running (more on reactors momentarily).  For this reason there is one last method to connect to the labrad manager, used below in our example client program.

OK, let's add some labrad functionality to our program.  Namely, we will want to to change the bias voltage going into the QPC for each point we choose.  To do so, we add the following to our program:

```python
from labrad.server import inlineCallbacks, returnValue
```
```python
class QPCDC(object):#Tkinter.Tk):
    name = 'QPC DC Measurments'
    ID = 6117
    
    def __init__(self,parent,peripheralDict):
        self.parent = parent
        self.periphs = peripheralDict
        #initialize and start measurement loop
        self.connect()
        self.initializeWindow()
    @inlineCallbacks
    def connect(self,cxn=None):
        """Connects to labrad, loads the last 20 log messages, and starts listening for messages from the adr server."""
        if cxn == None:
            #make an asynchronous connection to LabRAD
            from labrad.wrappers import connectAsync
            self.cxn = yield connectAsync(name = self.name)
        else:self.cxn = cxn
        self.voltageSource = self.cxn[ self.periphs['Voltage Source'][0] ] # select the voltage source server
        yield self.voltageSource.select_device( self.periphs['Voltage Source'][1] ) # select the address of the device
```
There are several pieces of the above code worth pointing out.  The `name` and `ID` at the top are necessary for connecting to Labrad and will be displayed in the Labrad Manager upon connection.  The `peripheralDict` is added in as an easy way to pass the GPIB addresses of peripherals we will connect to.

Notice the `yield` statement.  This is not a generator as you may have used them, but rather a feature of the twisted framework.  Normally, calls to a different server return a _Deferred Object_, meaning the value is not stored in the variable until later, when the function called is finished.  Meanwhile, the rest of your program will be executed as normal.  In other words, the program does not wait for the call to finish before moving on.  `yield` forces the program to wait until the call has finished, and the proper value is stored in your variable, before going on.  To use a `yield` statement in this way, one needs to add the decorator `@inlineCallbacks` to the function, as seen above.  Note that if you have inlineCallbacks, you need to use `returnValue()` instead of just `return`.  With our voltageSource defined, the statement we used above to set the voltage will now control the device!

I mentioned previously that we would use a different method to connect to labrad.  This way is easily seen in the code above.  We need to use this way here because it does not interfere with the reactor, which the other way does.  The **reactor** can be though of as the main loop that runs the whole program.  It keeps track of all the events that happen, etc.  When we first made our GUI, we used `mstr.mainloop()` to start the Tkinter reactor.  Labrad has a base on the asynchronous framework "twisted," which has its own set of reactors.  Fortunately, it is easy to use the twisted reactors with Tkinter by changing the following code:

```python
from twisted.internet import tksupport, reactor
```
```python
if __name__ == "__main__":
    peripheralDict = {  'Voltage Source':['SIM928 Server','SIM900 SRS Mainframe - GPIB0::2::SIM900::4'] } #{'device',['name','addr']}
    mstr = Tkinter.Tk()
    tksupport.install(mstr)
    app = QPCDC(mstr,peripheralDict)
    reactor.run()
```
```python
class QPCDC(object):
    def _quit(self):
        """ called when the window is closed."""
        self.parent.quit()     # stops mainloop
        self.parent.destroy()  # this is necessary on Windows to prevent
                               # Fatal Python Error: PyEval_RestoreThread: NULL tstate
        reactor.stop()   # this is the new part!
```

Congratulations, you have made an app to control a real instrument, and plot data!  Getting the resulting conduction through the QPC (using a Lab Brick) is not hard, but it would involve another library, so we just made it plot a line instead.

Before I let you go, I want to make a quick note about **packets**.  Continuously connecting to a server and calling its settings takes more data than necessary.  If you know you will call a bunch of settings on a single server in a row, we can use packets.  Packets simply group all the calls together to save bandwidth.  An example using a packet would look like:
```python
p = yield self.client.server_name.packet()
p.address(channel)
p.timeout(Value(1,'s'))
p.write('*CLS').write('*IDN?').read()
resp = yield p.send()
name = resp['read']    # if there are multiple 'read's, this will return a list (in order)
```

OK, that just about wraps up the labrad introduction.  Below are some servers that have already been created to make things easy for you!

## Labrad Servers

There are some special servers that have already been created to make things easy:

###gpib_server.py, gpib_device_manager.py
The gpib_server and gpib_device_manager both were developed by the Martinis Group (and slightly modified by myself), and work together to help control GPIB devices.  gpib_server uses the visa library to detect what devices are connected, and eventually, send the write, read, and query commands to the physical devices.  When devices are connected, the address is sent to the gpib_device_manager, which queries the IDN of the devices and keeps it on record with the address.  Then, whenever a device server is started, if the device name matches the first two parts of the IDN, that server will automatically be able to talk with the physical device.

###SIM900_server.py
Unfortunately, the SIM900 and all its modules hide behind a single GPIB address.  To get around this, I wrote this server to create an address for each module, in the form of GPIB0::4::SIM900::7, where the 4 represents the SIM900 GPIB address, and the 7 represents the slot number of the module.  The object representing the visa device is also modified so that it automatically connects to the correct model, and when the gpib_device_manager tries to identify the device, it is automatically directed to the modified device.  In other words, this server makes it look like each SIM900 module has its own address and can be treated like any other GPIB device.  Note that you will need to use select_device to select which SIM900 you want to use.

###labradnode
The node is a server that allows you to start other servers.  For example, the ADR program has on the order of 10 servers it needs to run, but we don't want to have to open each one before using it, so I put a script in the beginning to open all of them.  The node server is started by typing `twistd.py labradnode` into a cmd window.  Once it is started, we can send commands to it to start servers:
```python
cxn.node_name.start('some server name')
```
The node server knows about servers by looking in directories listed in the *registry*.  See below for more on that.  At the top of each of your servers, you should include a comment that looks like this:
```python
"""
### BEGIN NODE INFO
[info]
name = GPIB Device Manager
version = 1.3
description = Manages discovery and lookup of GPIB devices
[startup]
cmdline = %PYTHON% %FILE%
timeout = 20
[shutdown]
message = 987654321
timeout = 5
### END NODE INFO
"""
```
This tells the node server important info about the server and how to open it.  More information can be found [here](https://github.com/martinisgroup/pylabrad/wiki/The-Node).

###Explorer
The explorer is a great tool for debugging, as it is a simple GUI that allows you to call any settings on any active servers.  Simply right click on the server to create a packet, then add settings, and right click to send it.  Then click on each setting in the lowest box to view the response.

###Registry Editor
The registry is a simple way to store parameters, settings (not the function kind), etc. in a central place.  For example, the GPIB addresses for a bunch of devices, and other ADR Settings, are stored here.  The path to the registry is set in the labrad.ini file in the same directory from which the labrad manager is opened.  For our lab, this will be on the AFS drive under "Labrad Registry."  The registry editor is an easy way to edit these files with a GUI, but getting the information in code will look something like this:
```python
ADR_SETTINGS_PATH = ['','ADR Settings','ADR Square']
reg = self.client.registry # or cxn.registry
yield reg.cd(ADR_SETTINGS_PATH)
addr = yield reg.get('Power Supply GPIB Address')
```