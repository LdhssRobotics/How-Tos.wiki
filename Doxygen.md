## Automatic documentation 

The maintenance and reuse of software is most effective when the software is accompanied by accurate, up-to-date documentation. Unfortunately, the discipline of updating documentation when changing software is frequently sacrificed, especially under schedule pressure.

In response to this reality, numerous automatic documentation tools have been created, allowing developers to produce their system documentation directly from their code. This still requires discipline to constantly review code comments while updating code, and during peer reviews.

We use **[Doxygen](http://www.doxygen.org)** for our automatic documentation generation. Doxygen is broadly used in professional and open-source software organizations, and supports many languages including C++ and Java, which are used for FRC competitions.

## Comments

## Tags

## Windows installation 

Download the Windows installer [here](http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.9.1-setup.exe), and install normally. 

> This is a self-installing archive that includes the HTML and compressed HTML versions of the manual and the GUI frontend. It bundles 32-bit and 64-bit versions of doxygen.exe, and will install the right one based on the OS.<sup>1</sup>

## Ubuntu Linux installation

To install Doxygen on our software dev laptops:

- Use the Ubuntu Lauchpad to select and install the latest `doxygen` package. You will require `sudo` or `root` privileges.

OR...

1. Download the linux binaries [here](http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.9.1.linux.bin.tar.gz).

2. Extract the contents of the tarball to a convenient location. (A new directory inside your Downloads folder is fine.)

3. Download a `doxytag` file from [here](https://github.com/LdhssRobotics/How-Tos/raw/master/doxytag), and copy it into the `/bin` directory 

4. Open a shell window, `cd` to the (temporary) doxygen install folder, and issue these commands:

        chmod +x configure
        ./configure
        make install

  Check for success, and you're done. If your install fails, ask for help from other team members or start Googling!

## Eclipse plug in: eclox

The [eclox](http://home.gna.org/eclox/) Eclipse plugin provides direct control of Doxygen from within the IDE.

### Installation 

From within Eclipse, get the plugin from the update site, http://download.gna.org/eclox/update. This is the simplest way to install the plugin<sup>2</sup>:

1. Go to `Help > Install new software...`, then click `Add...` to add the eclox repository.

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/eclox-update.png]]

2. After clicking to go to the next dialog, check the checkbox beside the eclox plugin, then `Next...`.

3. Review the selection, accept the license, then `Done.`

### Use

You need to configure the path to your Doxygen installation for first-time use. `PATH` must include the Doxygen executable's folder.

**Generating documentation**:

In a project, click the eclox icon, which is a blue `@`-sign on the toolbar.

  [[https://github.com/LdhssRobotics/How-Tos/blob/master/images/eclox-toolbar-button.png]]
<br><sup>Image from [here](http://mcuoneclipse.com/2012/06/25/5-best-eclipse-plugins-1-eclox-with-doxygen-graphviz-and-mscgen/).</sup>

If your project already has a `Doxyfile` configured, select it. Otherwise, create one. In our projects, the documentation output should be stored in a `docs` or `html` folder at the top of the project.

*****
<sup>1</sup>From [Doxygen download page](http://www.stack.nl/~dimitri/doxygen/download.html).<br>
<sup>2</sup>See [this StackOverflow answer](http://stackoverflow.com/a/4149978).<br>