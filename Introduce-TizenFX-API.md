
## Background
If you are not too familiar with Tizen .NET, [Xamarin Forms](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/) could be the the first thought in mind when you think about it, because the Xamarin Forms is what makes developing Tizen .NET applications very familiar to many developers in some ways.

However, those developers who creates the Tizen .NET applications would end up finding how to use the platform-specific features on the application. For example, let's say, your application wants to get the system information from the device, or needs to use the multimedia features. [TizenFX](https://github.com/Samsung/TizenFX) is here to solve the situation. You know these features would make the application way functional.

## What is TizenFX
[TizenFX](https://github.com/Samsung/TizenFX) contains a huge variety of features that allow your applications to access the platform-specific functionalities. This functionality enables Xamarin.Forms applications to do things a native application can do.

See where the TizenFX API is at on the following image, and you would understand what part of application model now we are at.


![image](https://user-images.githubusercontent.com/14328614/49936289-e28c2980-ff16-11e8-9c41-1216cddd3db7.png)


The brief explanation for the each namespace of TizenFX is provided on the bottom of [this linked page](https://developer.tizen.org/development/api-reference/.net-application).

[TizenFX 4.0 API Reference](https://samsung.github.io/TizenFX/API4/) is also prepared, you should check this out too.
> **:warning: Make sure you use API version 4 for the both [`Samsung Smart TV 2018 TV models`](https://developer.samsung.com/tv/develop/specifications/tv-model-groups) and the `Galaxy Watch`.**
