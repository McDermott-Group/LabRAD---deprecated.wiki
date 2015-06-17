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