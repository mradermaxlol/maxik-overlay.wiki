### Overview
Alongside default USE flags there are two ebuild's own flags, which were finally made useable after [this](https://github.com/mradermaxlol/wine-d3d9-gentoo/commit/3fd8fa4183f9adc3e79b677ac1bb4ef1a6572c72) and [this](https://github.com/mradermaxlol/wine-d3d9-gentoo/commit/95f431d45e51215bc3609ea5cf6b27eb9ac30531) commits. Those to flags are **staging** and **d3d9**.  
### Use cases
These two flags allow your installation to be exactly what you need.  
**Example:** you want to have Wine with Nine, but want no staging. You just disable **staging** flag and leave **d3d9** enabled. You will have vanilla Wine with Nine patchset.  
**Everything's similar if you combine flags your way.**  
> Please note that Wine built with **d3d9** USE flags will require Mesa built with aforementioned flags to make Nine work.