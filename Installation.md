## Download

1. [Download Latest Version](https://github.com/BardoBard/Trajectory-Hotspots-Visualization/releases/latest) and unzip.
2. Make a config.txt (or use the existing one).
3. Add all the configuration options to the config file, see [configuration](configuration).
4. Run the executable from the unzipped folder and give it the location of your config.txt file as argument.
5. Enjoy!

**If this is all you want, you can skip the rest of this page.**

***

## Build (Optional for development)

If you wish to clone the repository, follow the instructions below.

clone with submodules

```bash
git clone --recursive -j8 --branch "master" https://github.com/BardoBard/Trajectory-Hotspots-Visualization.git "Visualization"
```
\
This assumes you have [vcpkg](https://vcpkg.io/en/getting-started.html) and [cmake](https://cmake.org/install/) installed. If not, follow the instructions on their website.

```bash
vcpkg install qt5
vcpkg install cgal
vcpkg install opengl

vcpkg integrate install
```

vcpkg integrate install is for connecting vcpkg to visual studio.

### Optional

Get the latest version of [Trajectory-Hotspots](https://github.com/NHLStenden-ISAL/Trajectory_Hotspots) library.

It's recommended to not do this, there might be a mismatch between the library and the visualization tool.

The newest version will most likely be installed with the latest version

```bash
git submodule update --remote --merge
```

