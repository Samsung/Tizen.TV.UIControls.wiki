
If you are a Xamarin Forms developer, now it is the time to run your applications on TV!


> If you are new to develop Tizen .NET applications, strat with [installing Visual Studio Tools for Tizen](https://developer.tizen.org/development/visual-studio-tools-tizen/installing-visual-studio-tools-tizen).


### Development Environment
On Tizen Package Manager -> Extension SDK -> Install "TV Extensions-4.0" and "Samsung Certificate Extension"

> (2018 models of Smart TV)[https://developer.samsung.com/tv/develop/specifications/tv-model-groups] which use Tizen 4.0 as a platform are supposed to support Tizen .NET application.

### Connect SDK to TV
You can connect your SDK to a TV device as a remote device.
Before you connect to the TV, make sure
- your computer and the TV are on the same network.
- you prepare a certificate profile

First, on your TV device
1. Enable Developer Mode
    1.  Open the "Smart Hub"
    2.  Select the "Apps" panel

        ![image](https://user-images.githubusercontent.com/14328614/43303542-26bb9ae8-91ab-11e8-93bc-105352520b61.png)
    3. In the "Apps" panel, enter "12345" using the remote control or the on-screen number keypad
       You wil then see the secret popup appers :open_mouth: 

       ![image](https://user-images.githubusercontent.com/14328614/43303584-545398e8-91ab-11e8-82ef-d1578593d174.png)
    4. Switch "Developer mode" to "On"
    5. Enter the host PC IP which you want to connect to the TV to, and click "OK"
    6. Reboot the TV

       ![image](https://user-images.githubusercontent.com/14328614/43303645-9ef2edf4-91ab-11e8-833c-8c043c7abb98.png)

After the reboot, open the "Apps" panel and check out the "Developer Mode" is marked at the top of the screen.

![image](https://user-images.githubusercontent.com/14328614/43303729-131adba6-91ac-11e8-9a10-6761b94b8cc5.png)
