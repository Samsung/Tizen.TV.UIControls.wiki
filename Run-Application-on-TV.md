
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

1. Enable Developer Mode on your TV device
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

2. Connect the TV to SDK
    1. On your Visual Studio, go to "Tools > Tizen > Tizen Device Manager"

       ![image](https://user-images.githubusercontent.com/14328614/43303880-bd984c1c-91ac-11e8-8e3c-ff3312d58f27.png)

    2. Click "Remote Device Manager" and "+" to add a TV

       ![image](https://user-images.githubusercontent.com/14328614/43303991-2dd7915e-91ad-11e8-841a-44bc829e852c.png)

    3. In the "Add Device" popup, enter the information for the TV you want to connect to and click Add

       ![image](https://user-images.githubusercontent.com/14328614/43304079-85a9035e-91ad-11e8-9302-00a27b6bc5a4.png)

    4. Back to the Device Manager window, select the TV from the list, and switch "Connection" to "On"

      ![image](https://user-images.githubusercontent.com/14328614/43304156-f1547520-91ad-11e8-91ab-0ef6fc0ee434.png)

Now you are ready to launch your applications on the TV. What a moment!