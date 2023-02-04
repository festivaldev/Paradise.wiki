# Server Installation

> :warning: If you're not hosting your own server and you only want to play UberStrike, you can safely ignore these instructions!

## Requirements
* .NET Framework 4.8
* UberStrike [[installed from Steam|Installation-Client]] for required assemblies
* [Photon OnPremise Server SDK v4.0.29-11263](https://dashboard.photonengine.com/en-US/download/photon-server-sdk_v4-0-29-11263.exe) (login required)

## Instructions
* Download the [latest Server release](https://github.com/festivaldev/Paradise/releases/latest/download/Paradise-Server-win_x86_64.zip) (Windows only)
* Extract the Zip file into a directory of your choice
* Download and extract the [Photon OnPremise Server SDK](https://dashboard.photonengine.com/en-US/download/photon-server-sdk_v4-0-29-11263.exe) to a directory of your choice. As it's a self extracting 7-Zip file, you can just open this in 7-Zip instead of running the `.exe`
* Due to legal reasons, some assembly files cannot be shipped with Paradise, so you'll need to do copy them in order to run the server
    * **Option 1**: Run `InstallDependencies.bat`, which will copy the required assemblies to the correct paths for you.
    * **Option 2**: You can also copy the required assemblies yourself. Just make sure everything is in the correct place:
        * **Paradise.Realtime** requires the following assemblies to be copied into the `bin` folder
            * `<path to Photon>/Photon-OnPremise-Server-SDK_v4-0-29-11263/lib/`
                * ExitGames.Logging.Log4Net.dll
                * ExitGamesLibs.dll
                * Photon.SocketServer.dll
            * `<path to UberStrike>/UberStrike_Data/Managed`
                * UnityEngine.dll
        * **Paradise.WebServices** requires the following assemblies to be copied into its root folder
            * `<path to UberStrike>/UberStrike_Data/Managed`
                * UnityEngine.dll
* Copy the contents of `<path to Photon>/Photon-OnPremise-Server-SDK_v4-0-29-11263/deploy/bin_Win64/` (or `bin_Win32` if you're running a 32-bit system) into the `photon` directory
* _Optional_: If you have a Photon license, you may copy it into the `photon` directory. If you do not add any license, you will be limited to 20 concurrent players.
* Install the Paradise Windows Service by running `Paradise.WebServices/Paradise.WebServices.exe` with the `--install` parameter as an administrator. The service will be started automatically.
    * To uninstall the service, simply run `Paradise.WebServices/Paradise.WebServices.exe` with the `--uninstall` parameter as an administrator
    * If you wish to not install the Paradise Web Services as a Windows Service, run `Paradise.WebServices/Paradise.WebServices.exe` with the `-c` parameter instead.  
* _Optional_: Run `Paradise.WebServices/Paradise.WebServices.exe` without any parameters to launch the tray application.  
A UberStrike icon will appear in your system tray, allowing you to control each service, the file server (used for map icons and client updates) and the database connection.  
Please note that running the tray application requires Paradise to be already running in either Service or Console mode.

### Firewall

To allow players from outside to connect to your Paradise Server, you'll need to add two Inbound Rules to your Firewall.  
Open **Windows Defender Firewall with Advanced Security**, select **Inbound Rules** and click **New Rule**. You'll need two rules:

For TCP Connections:
* Rule Type: Port
* Protocol: TCP
* Specific local ports: `8080, 8081` (default, substitute with the ports you're using for `Paradise.WebServices`)
* Allow the connection
* Profile: `Private` & `Public`
* Name: `Paradise.WebServices` or any other name, description is optional

For UDP Connections:
* Rule Type: Port
* Protocol: UDP
* Specific local ports: `5055, 5155`
* Allow the connection
* Profile: `Private` & `Public`
* Name: `Paradise.Realtime` or any other name, description is optional

You may need to reboot for the rules to be applied. The Windows firewall can be a little bit tricky.

### HTTPS/SSL

As HTTPS/SSL is enabled by default, you may want to check [[Setting up HTTPS/SSL|Configuration-Setting-up-HTTPS-SSL]], or else clients won't be able to connect to your server at all. Alternatively, you can disable HTTPS/SSL as described in [[Server|Configuration-Server]], but it's recommended to just leave it enabled.