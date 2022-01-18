Welcome to the CmlLib.Core.Auth.Microsoft.UI wiki!

## CmlLib.Core.Auth.Microsoft
This is library for new minecraft login feature which uses Microsoft Xbox account instead of classic mojang account.  
For Microsoft Xbox login, It requires three steps: **Microsoft OAuth**, **Xbox Authentication**, **Minecraft Authentication**.  
This library wraps two library: [XboxAuthNet](https://github.com/AlphaBs/XboxAuthNet) for **Microsoft OAuth** and **Xbox authentication** feature, and [CmlLib.Core](https://github.com/CmlLib/CmlLib.Core) for **Minecraft authentication**.  
However, **Microsoft OAuth** feature in this library is incomplete. Launcher should display Microsoft OAuth web page to user and the user should login within Microsoft's web page.  

To display Microsoft OAuth web page, CmlLib provides two libraries: [CmlLib.Core.Auth.Microsoft.UI](#CmlLib.Core.Auth.Microsoft.UI) and [CmlLib.Core.Auth.Microsoft.MsalClient](#CmlLib.Core.Auth.Microsoft.Msal)

It also contains utility features like caching sessions and error handling.  

## CmlLib.Core.Auth.Microsoft.UI
UI library for minecraft login with microsoft xbox account.  
It shows new Form/Window displaying Microsoft OAuth web page using WebView2.  
- Integration with WinForm/WPF
- No Client ID required (Mojang's Client ID is used)
- WebView2 runtime required (end-user should install WebView2 runtime)
- Only Windows 7+ supported

#### [CmlLib.Core.Auth.Microsoft.UI.WinForm](CmlLib.Core.Auth.Microsoft.UI.WinForm)
Provides WinForm [Form]() that display Microsoft OAuth login page and create the Minecraft session.

#### [CmlLib.Core.Auth.Microsoft.UI.Wpf](CmlLib.Core.Auth.Microsoft.UI.Wpf)
Provides Wpf [Window]() that display Microsoft OAuth login page and create the Minecraft session.

## [CmlLib.Core.Auth.Microsoft.MsalClient](CmlLib.Core.Auth.Microsoft.MsalClient)
Provides wrapper class for minecraft login with [MSAL.NET](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet) library.  
All Microsoft OAuth process is handled by MSAL.NET. You can authenticate with embedded webview or system browser.
- Support all platform (Windows, Linux, macOS)
- No additional runtime required (no WebView2 runtime required)
- Client ID required (All developer should obtain their own Client ID)