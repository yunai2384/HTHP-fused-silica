import numpy as np
import matplotlib.gridspec as gridspec
from scipy.stats import gaussian_kde
def smooth_discrete_data(data):
  xy = np.vstack([data[:,0], data[:,1]])
  kde = gaussian_kde(xy)
  xmin, xmax = data[:,0].min(), data[:,0].max()
  ymin, ymax = data[:,1].min(), data[:,1].max()
  X, Y = np.mgrid[xmin:xmax:200j, ymin:ymax:200j]
  positions = np.vstack([X.ravel(), Y.ravel()])
  Z = np.reshape(kde(positions).T, X.shape)
  return xmin, xmax, ymin, ymax, Z


siosi = np.loadtxt('neb_data/siosi.dat')
osio = np.loadtxt('neb_data/osio.dat')
sio = np.loadtxt('neb_data/sio.dat')
oo = np.loadtxt('neb_data/oo.dat')
sisi = np.loadtxt('neb_data/sisi.dat')
CN = np.loadtxt('neb_data/CN.dat')

XYsiosi = smooth_discrete_data(siosi) # xmin, xmax, ymin, ymax, Z
XYosio = smooth_discrete_data(osio) # xmin, xmax, ymin, ymax, Z
XYsio = smooth_discrete_data(sio) # xmin, xmax, ymin, ymax, Z
XYoo = smooth_discrete_data(oo) # xmin, xmax, ymin, ymax, Z
XYsisi = smooth_discrete_data(sisi) # xmin, xmax, ymin, ymax, Z
XYCN = smooth_discrete_data(CN) # xmin, xmax, ymin, ymax, Z

pDefSet(20,20)
fig = plt.figure(figsize=(10,8))
ax = [plt.subplot(2,3,i+1) for i in range(6)]
#plt.hexbin(siosi[:,0],siosi[:,1], gridsize=90, cmap='viridis',vmin=0,vmax=20) # 
ax[0].imshow(XYsio[4].T, origin='lower', aspect='auto', extent=XYsio[:4], cmap='viridis')
ax[1].imshow(XYoo[4].T, origin='lower', aspect='auto', extent=XYoo[:4], cmap='viridis')
ax[2].imshow(XYsisi[4].T, origin='lower', aspect='auto', extent=XYsisi[:4], cmap='viridis')
ax[3].imshow(XYCN[4].T, origin='lower', aspect='auto', extent=XYCN[:4], cmap='viridis', vmin=0, vmax=0.2)
ax[4].imshow(XYsiosi[4].T, origin='lower', aspect='auto', extent=XYsiosi[:4], cmap='viridis')
ax[5].imshow(XYosio[4].T, origin='lower', aspect='auto', extent=XYosio[:4], cmap='viridis')
#plt.colorbar(label="Density")
ax[0].set_ylim(1.5,3.18)
ax[1].set_ylim(2.2, 3.18)
ax[2].set_ylim(2.2, 3.18)
ax[3].set_ylim(3.0,6.0)
ax[4].set_ylim(75, 170)
ax[5].set_ylim(75, 170)

ax[0].hlines(y=1.64, xmin=0, xmax=12, colors='cyan', linestyles='--')
ax[1].hlines(y=2.67, xmin=0, xmax=12, colors='cyan', linestyles='--')
ax[2].hlines(y=3.08, xmin=0, xmax=12, colors='cyan', linestyles='--')
ax[3].hlines(y=4, xmin=0, xmax=12, colors='cyan', linestyles='--')
ax[4].hlines(y=145, xmin=0, xmax=12, colors='cyan', linestyles='--')
ax[5].hlines(y=109, xmin=0, xmax=12, colors='cyan', linestyles='--')
for i in range(len(ax)):
  ax[i].vlines(x=2, ymin=0, ymax=180, colors='r', linestyles='--')
  ax[i].set_xticks([0,5,10])
  ax[i].set_xlim([0,11])

plt.subplots_adjust(top = 0.99, bottom = 0.05, left = 0.05, right = 0.99, hspace = 0.3, wspace = 0.5)
#plt.savefig('7odci_break.tiff',dpi=100)
plt.show()

