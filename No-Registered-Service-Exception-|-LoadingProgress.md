# Problem | No Registered Service Exception

For the longest time I was trying to figure out how to solve this problem.

![Problem-No-Registered-Service-Exception](https://github.com/user-attachments/assets/9dd58186-ab2a-4f00-99ce-e834a10a0886)


The application runs fine, but if I <mark>copy and paste the url to another tab</mark> I get this error complaining about the `ApiClient` **not being registered**.


![ApiClient-is-auto-generated-by-NSwag](https://github.com/user-attachments/assets/fd5bdbc5-169b-41ca-b355-c82abce36139)


### Working out the problem

I have a lot of experience with Blazor Server (e.g. [LivingMessiahBlazor
](https://github.com/livingmessiah/LivingMessiahBlazor) ) but very little with WASM and API's.  

The error was suggesting to me that when I did the copy/paste thing, the client code hadn't been fully loaded down to the browser, so it throws an exception.  So how then do I fix it? Is there some part of the [Blazor Event Lifecycle](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/lifecycle?view=aspnetcore-8.0) that I was not getting?



#### Stack Overflow Question
[copy and paste the url causes a no registered service for ApiClient using fast-endpoints](https://stackoverflow.com/questions/79153757/copy-and-paste-the-url-causes-a-no-registered-service-for-apiclient-using-fast-e)

#### 
[Discord Question ](https://discord.com/channels/933662816458645504/1302757311378620537)


# Ultimate Solution
As I stated in the questions I asked above, the problem wasn't FastEndpoints or me not setting up the blazor events 

### .Net 7 ➡️ .Net 8 | More option necessitates more responsibility

I remember playing around with Blazor WASM web apps before .Net 8 and I remembered that they would have a _loading progress spinner_ thing that would indicate to the user the apps not ready yet (which is different from Blazor Server).  But with [my app](https://github.com/JohnMarsing/Mhb-FastEndpoints-Hosted-Blazor-Wasm) which was created as a WASM Web App using .Net 8, that spinner thing isn't built in.  

The reason is because .Net 8 web apps gave the developer a lot more options with fine tuning how the app will behave.  It gave them the option how to get the best of both Blazor Server and Blazor WASM.  But in doing so, it had a down side in that assumptions could not be made like there was with .Net 7 where there was a clearer distinction between the two technologies.

### [Client-side loading progress indicators | Docs](https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/startup?view=aspnetcore-8.0#client-side-loading-progress-indicators)


> A loading progress indicator shows the loading progress of the app to users, indicating that the app is loading normally and that the user should wait until loading is finished.

### [Blazor Web App loading progress](https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/startup?view=aspnetcore-8.0#blazor-web-app-loading-progress)

> The **loading progress indicator** used in Blazor **WebAssembly apps** <mark>isn't present in an app created from the Blazor Web App project template</mark> [_like it was in .Net 7_]. 

> Usually, a loading progress indicator isn't desirable for **interactive WebAssembly components** because Blazor Web Apps prerender client-side components on the server for fast initial load times. For <mark>mixed-render-mode</mark> situations, the framework or developer code must also be careful to avoid the following problems:

> - Showing multiple loading indicators on the same rendered page.
> - Inadvertently discarding prerendered content while the .NET WebAssembly runtime is loading.

### Not my problem
This isn't a problem for me because I'm not using mixed-render-mode, see below.

### My `App.razor`
- MyHebrewBible is setup to use **global Interactive Web Assembly render mode**.
- Server App (MyHebrewBible\MyHebrewBible\Components\)

```html
  <HeadOutlet @rendermode="InteractiveWebAssembly" />

  <Routes @rendermode="InteractiveWebAssembly" />
```


> A future release of .NET might provide a framework-based loading progress indicator. In the meantime, <mark>**you can add a custom loading progress indicator to a Blazor Web App**</mark> [_like there was in .Net 7_].

> Create a LoadingProgress component in the .Client app that calls [OperatingSystem.IsBrowser](https://learn.microsoft.com/en-us/dotnet/api/system.operatingsystem.isbrowser):

> `OperatingSystem.IsBrowser` method
Indicates whether the current application **is running as WASM in a browser**.

> - When false, display a loading progress indicator while the Blazor bundle is downloaded and before the Blazor runtime activates on the client.
> - When true, render the requested component's content.

> The following demonstration uses the **loading progress indicator** found in apps created from the Blazor WebAssembly template, including a modification of the styles that the template provides. The styles are loaded into the app's `<head>` content by the [HeadContent](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.web.headcontent) component. For more information, see Control head content in ASP.NET Core Blazor apps.

### `LoadingProgress.razor`

![LoadingProgress-1-defined](https://github.com/user-attachments/assets/0f04e036-7224-48fc-8dbb-17cd21093ac4)

> In a component that adopts Interactive WebAssembly rendering, wrap the component's Razor markup with the `LoadingProgress` component. 


![LoadingProgress-2-in-use](https://github.com/user-attachments/assets/583d1db3-4380-4122-a2ba-bc23602dc152)

# Conclusion
Wrapping the `LoadingProgress` component around code that injects the `ApiClient` solved my problem. I can know copy/past the url into another tab and not get a _No Registered Service Exception_ 😁