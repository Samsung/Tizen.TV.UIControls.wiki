To .NET and Xamarin.Forms developers, we are very excited to share how to run Xamarin.Forms applications on the actual Samsung Smart TV 2018 models.
Running Xamarin.Forms applications on the TV product will help Xamarin.Forms to extend its influence to the world. <br/>
Try out and feel the remarkable moment to run your applications on the Samsung Smart TV!

If you have a Tizen project already added on your application, you are ready to go.
Or the [generous blog](https://blog.xamarin.com/add-tizen-projects-xamarin-forms-apps/) is right here to help you with adding the Tizen project.

> **:warning: .NET app is only supported on Samsung Smart TV 2018 or later models which use Tizen 4.0 as a platform. <br/> See [here](https://developer.samsung.com/tv/develop/specifications/tv-model-groups) for a detailed support model.**

> If you are totally new to develop a Tizen .NET application, start by browsing the [Tizen development guides](https://developer.tizen.org/development/guides/.net-application) and installing [Visual Studio Tools for Tizen](https://developer.tizen.org/development/visual-studio-tools-tizen/installing-visual-studio-tools-tizen).

<br/>

## Development Environment
### Windows
If you have `Visual Studio Tools for Tizen` installed, you are almost done for the development environment.
If you are not, [install the extension tool](https://developer.tizen.org/development/visual-studio-tools-tizen/installing-visual-studio-tools-tizen) first. Installing Tizen SDK automatically follows after.
### Mac
No extension tool for Visual Studio for Mac is provided. You should download and install `Tizen SDK` on [here](https://developer.tizen.org/development/tizen-studio/download).


---

Now, check out 2 more extensions on `Tizen Package Manager` (Tools > Tizen > Tizen Package Manager)
> For Mac users, launch the `package-manager` on Mac.
- Samsung TV Extension
- Samsung Certificate Extension

You can find the extensions on "Extension SDK" tab, and install those if they are not.

![image](https://user-images.githubusercontent.com/14328614/43304373-d6b7a6c8-91ae-11e8-9ace-b7c340ecf078.png)

<br/>

## Connect SDK to TV
You can connect your SDK to a TV device as a remote device.
Before you connect to the TV, make sure
- your computer and the TV are on the same network.
- you prepare a certificate profile.

<br/>

1. Enable Developer Mode on your TV device
    1.  Open the "Smart Hub".
    2.  Select the "Apps" panel.

        ![image](https://user-images.githubusercontent.com/14328614/43303542-26bb9ae8-91ab-11e8-93bc-105352520b61.png)

    3. In the "Apps" panel, enter "12345" using the remote control or the on-screen number keypad.
       You will then see the secret popup appears. :open_mouth:

       ![image](https://user-images.githubusercontent.com/14328614/43303584-545398e8-91ab-11e8-82ef-d1578593d174.png)
    4. Switch "Developer mode" to "On".
    5. Enter the host PC IP which you want to connect to the TV, and click "OK".
    6. Reboot the TV.

       ![image](https://user-images.githubusercontent.com/14328614/43303645-9ef2edf4-91ab-11e8-833c-8c043c7abb98.png)

After the reboot, open the "Apps" panel and check out the "Developer Mode" is marked at the top of the screen.

![image](https://user-images.githubusercontent.com/14328614/43303729-131adba6-91ac-11e8-9a10-6761b94b8cc5.png)

<br/>

2. Connect the TV to SDK
    1. On your Visual Studio, go to "Tools > Tizen > Tizen Device Manager".
       > For Mac users, launch `device-manager` on Mac.

       ![image](https://user-images.githubusercontent.com/14328614/43303880-bd984c1c-91ac-11e8-8e3c-ff3312d58f27.png)

    2. Click "Remote Device Manager" and "+" to add a TV.

       ![image](https://user-images.githubusercontent.com/14328614/43303991-2dd7915e-91ad-11e8-841a-44bc829e852c.png)

    3. In the "Add Device" popup, enter the information for the TV you want to connect to and click Add.

       ![image](https://user-images.githubusercontent.com/14328614/43304079-85a9035e-91ad-11e8-9302-00a27b6bc5a4.png)

    4. Back to the Device Manager window, select the TV from the list, and switch "Connection" to "On".

      ![image](https://user-images.githubusercontent.com/14328614/43304156-f1547520-91ad-11e8-91ab-0ef6fc0ee434.png)

When the TV is successfully connected, you can see the TV is connected as a device on the Visual Studio toolbar.

![image](https://user-images.githubusercontent.com/14328614/43308780-93f97226-91bd-11e8-9925-ca750b8191c0.png)

Now you are ready to launch your applications on the TV. What a moment!

<br />

## Launch Application
### Visual Studio (Windows)
On window, you have everything prepared by connecting the TV as a device. You can launch your application right through the Visual Studio. I normally use the shortcut, `Ctrl + F5`, to quickly start the application.

> Debug mode will be available in the future

### Visual Studio for Mac
You can use Terminal to install and launch the application, because no Tizen extension tool is provided for Visual Studio for Mac.
After building the Tizen project, go to Terminal, move to the output folder and execute the commands like following.

```sh
MacBook:~ jay$ sdb install org.tizen.example.Hello.Tizen-1.0.0.tpk
MacBook:~ jay$ sdb shell 0 execute <APP_ID>
```
> `sdb` tool is located where Tizen Studio is installed, for example `~/tizen-studio/tools/`.

> You can check the `<APP_ID>` in the `tizen-manifest.xml` file.

---

The application you installed on the TV will be automatically removed when the TV is turned off and on with cold boot.


## Start Now
The most tricky part will be to find a TV around you or maybe to get a new one, but you will find it worth to try launching your .NET applications on the Samsung Smart TV. If you are a Xamarin.Forms developer, you are also a TV application developer from now. <br/>
Next time I will come up with [Publishing Your TV Application](https://github.com/Samsung/Tizen.TV.UIControls/wiki/Publish-Your-.NET-Application-on-Samsung-Smart-TV).
