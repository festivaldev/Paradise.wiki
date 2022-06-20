# Building

> :warning: If you're not a developer and you only want to play UberStrike, you can safely ignore these instructions!

To begin building Paradise and its components, prepare the project as described below:

* Clone this repository
* Make sure required assemblies have been copied to `AssemblyReferences` (as per [[Building Requirements]])
* Open `Paradise.sln` using Visual Studio 2019 or later`
* If not done automatically, restore the missing NuGet packages by right-clicking the root node ("Paradise") inside the Solution Explorer and selecting **Restore NuGet Packages**

Once the solution is opened in Visual Studio, make sure to select the "Release" build scheme (next to the green "play" symbol in the toolbar).  
This will copy the build output into the `build` directory.

Each Paradise component (Client, Web Services and Realtime Applications) is linked through build dependencies, so for compiling a single component, you'll only need to (re-)build a single project, as described below:

## Client

Building the client binaries is done using the `Paradise.Client.Bootstrap` project, located inside the `Client` group. This will build both the bootstrap and the actual Paradise client and copy it to both `build\client\win32` and - for ease of development - to your local UberStrike directory. You may need to adapt this path to your local UberStrike directory.  
This second post-build job is optional and can be disabled by removing the build event scripts of both `Paradise.Client` and `Paradise.Client.Bootstrap` (right-click on a project → Properties → Build Events → Post-build event command line).

## Web Services

The Paradise Web Services are compiled using the `Paradise.WebServices.ServiceHost` project in the `WebServices` group. If you'd like to compile the optional tray application used to control the Windows service, you can do so by building the `Paradise.WebServices.GUI` project. The compiled binaries for both projects are placed in `build\server\Paradise.WebServices`.

For running the Web Services locally for testing purposes, see [[Server Installation|Installation-Server]].

## Photon Realtime Applications

The Photon Realtime Applications, CommServer (used for communication) and GameServer (the actual gameplay logic), can be compiled by building the `Paradise.Realtime` project located inside `Realtime`. The build output will be located in `build\server\Paradise.Realtime\bin`.

For testing, you can install Photon locally by copying it to `build\server\photon`, as described in [[Server Installation|Installation-Server]].