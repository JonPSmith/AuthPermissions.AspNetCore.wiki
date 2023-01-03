If you build an application using the AuthP library, then by default any of the messages and errors from the AuthP services will be in generic English. But since AuthP version 4.1.0 you can can either:

1. Change the messages / errors coming from the internal code into another language.
2. Or if your application is used in multiple countries you can support many languages.

.NET refers to supporting many languages as _localization_ and alongside localization is _globalization_, which is about input and displaying data in the right format (e.g. date formats). Both the localization and globalization are controlled by the _culture_ of the user or application, for instance the culture with a `Name` of "en-US" is American English with the "Color" spelling and a date format of "month/day/year". See this [Microsoft document](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization) about all these concepts.

## Localization is turned off by default

Version 4.1.0 of AuthP library has a built-in localization system, which is turned off by default. This means you can use the AuthP library using English without having to set up the .NET localization services, which isn't a quick thing to set up. Had to do some 'magic' so that the NuGet works normally and you only have to setup the .NET localization if you want extra languages. That means you can use or upgrade to the 4.1.0 without any more work (unless you want to add / change the languages).

This 'magic' is provided by a my library, called [Net.LocalizeMessagesAndErrors](https://github.com/JonPSmith/Net.LocalizeMessagesAndErrors). You might like to read [this article](https://www.thereformedprogrammer.net/improving-the-support-of-multiple-languages-in-net-applications/) which explains more about .NET localization and why I created this new library to make localization work in the AuthP library.

## But if your need localization you can turn it on

But if you want replace the English messages with a different language or support many languages in your application, then you need to set up the .NET localization and the AuthP localization. This is detailed in the [Usages -> Supporting multiple languages](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Supporting-multiple-languages) document.
 
Also, I have altered the [Example1 ASP.NET Core app](https://github.com/JonPSmith/AuthPermissions.AspNetCore/tree/main/Example1.RazorPages.IndividualAccounts) using the new library to support both the normal English and a French version of the AuthP's services, plus **some** of the frontend to show English or French depending on the set culture. The figure below shows the same view in English and French, especially note that the red error message came from the AuthP's Roles admin code.

![Example of English / French localization](https://github.com/JonPSmith/AuthPermissions.AspNetCore/blob/main/docs/images/LocalizationEngishFrench.png)


# Additional resources

- [How to turn on the AuthP's localization service](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Startup-code#4-setupauthplocalizationtresource)
- [Usages -> Supporting multiple languages](https://github.com/JonPSmith/AuthPermissions.AspNetCore/wiki/Supporting-multiple-languages)

