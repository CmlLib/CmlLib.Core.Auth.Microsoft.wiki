# CmlLib.Core.Auth.Microsoft.MsalClient
Provides wrapper class for minecraft login with MSAL.NET library.  
All Microsoft OAuth process is handled by MSAL.NET. You can authenticate with three ways: embedded webview, system browser, device code.  

## Install

Install Nuget package:
- [CmlLib.Core.Auth.Microsoft.MsalClient](https://www.nuget.org/packages/CmlLib.Core.Auth.Microsoft.MsalClient)


## Usage

```csharp
using CmlLib.Core.Auth;
using CmlLib.Core.Auth.Microsoft.MsalClient;
using Microsoft.Identity.Client;
```

### Initialize application

Before to use MsalClient, You should acquire your own ClientID.
[Create Client ID for MsalClient](https://github.com/CmlLib/CmlLib.Core.Auth.Microsoft/wiki/Create-Client-ID-for-MsalClient)

```csharp
// 'app' is used during all authentication process. Initialize once and store at static field.
// get your own CLIENT-ID: https://github.com/CmlLib/CmlLib.Core.Auth.Microsoft/wiki/Create-Client-ID-for-MsalClient
IPublicClientApplication app = await MsalMinecraftLoginHelper.BuildApplicationWithCache("CLIENT-ID");
```

### LoginInteractive

```csharp
MSession session; // result
try
{
    // login using cached session
    session = await MsalMinecraftLoginHelper.LoginSilent(app);
}
catch (Exception ex)
{
    // login with user interaction. show embedded webview or system web browser
    session = await MsalMinecraftLoginHelper.Login(app);
}
```

### Logout

```csharp
await MsalMinecraftLoginHelper.RemoveAccounts(app);
```

### Example

[MsalClientTest project](https://github.com/CmlLib/CmlLib.Core.Auth.Microsoft.UI/blob/master/MsalClientTest/Form1.cs)