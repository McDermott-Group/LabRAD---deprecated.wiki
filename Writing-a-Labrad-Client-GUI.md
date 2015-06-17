


```python
import matplotlib as mpl
mpl.use('TkAgg')
import pylab
import Tkinter
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg, NavigationToolbar2TkAgg

class QPCDC(object):
    """Provides a GUI to measure the DC steps on a QPC"""
    
    def __init__(self,parent):
        self.parent = parent
        self.initializeWindow()
        
    def initializeWindow(self):
        """Creates the GUI."""
        root = self.parent
        # set up window
        root.wm_title('QPC DC Measurement')
        root.title('QPC DC Measurement')
        w, h = root.winfo_screenwidth(), root.winfo_screenheight()
        root.geometry("%dx%d+0+0" % (w/2, 0.9*h))
        # comment box log
        self.log = Tkinter.Text(master=root, height=5)
        self.log.pack(side=Tkinter.TOP, fill=Tkinter.X)
        # temp plot
        self.fig = pylab.figure()
        self.ax = self.fig.add_subplot(111)
        self.ax.set_title('Realtime QPC Measurement\n\n\n')
        self.ax.set_xlabel('$V_{gate}$ [V]')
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
        
        #shows settings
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
        
        self.fig.tight_layout()
        
        root.protocol("WM_DELETE_WINDOW", self._quit) #X BUTTON
        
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
    mstr = Tkinter.Tk()
    tksupport.install(mstr)
    app = QPCDC(mstr,peripheralDict)
    mstr.mainloop()
```