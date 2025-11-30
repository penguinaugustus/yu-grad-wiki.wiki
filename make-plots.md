```
#------------ Function definitions ---------------
def set_subplot_axes_lim(ax, matchx=True, matchy=True):
    xmin = ax[0].get_xlim()[0]
    xmax = ax[0].get_xlim()[1]
    ymin = ax[0].get_ylim()[0]
    ymax = ax[0].get_ylim()[1]
    for i in range(len(ax)):
        if ax[i].get_xlim()[0] < xmin:
            xmin = ax[i].get_xlim()[0]
        if ax[i].get_xlim()[1] > xmax:
            xmax = ax[i].get_xlim()[1]
        if ax[i].get_ylim()[0] < ymin:
            ymin = ax[i].get_ylim()[0]
        if ax[i].get_ylim()[1] > ymax:
            ymax = ax[i].get_ylim()[1]
    for i in range(len(ax)):
        if matchx:
            ax[i].set_xlim([xmin,xmax])
        if matchy:
            ax[i].set_ylim([ymin,ymax])

# ----------- Graph style formatting -------------
matplotlib.rcParams['font.size'] = 18
matplotlib.rcParams['text.usetex'] = False
# matplotlib.rcParams['font.family'] = 'sans-serif'
# matplotlib.rcParams['font.sans-serif'] = 'Arial'
matplotlib.rcParams['mathtext.fontset'] = 'custom'
matplotlib.rcParams['mathtext.rm'] = 'sans'
matplotlib.rcParams['mathtext.it'] = 'sans:italic'
matplotlib.rcParams['mathtext.default'] = 'it'
plt.rcParams.update({'axes.linewidth': 1.5})
plt.rcParams.update({'xtick.major.width': 2.5})
plt.rcParams.update({'xtick.direction': 'in'})
plt.rcParams.update({'ytick.direction': 'in'})
plt.rcParams.update({'ytick.major.width': 2.5})
plt.rcParams.update({'errorbar.capsize': 1.5})
```

```
import matplotlib.pyplot as plt
plt.style.use("mystyle")
```