## 1. Add Shakti.net to your project

This can be done by either adding  the dll or installing the nuget package
```nuget
PM> Install-Package NetflixShakti.net
```
## 2. Get user credentials
Because the Shakti api is user specific you need to implement an authentication method.
The best user friendly/trustworthy method is trough a WebBrowser in the application. It can be done another way if you prefer.
```c#
private void SetupBrowser()
{
   //this can also be done in the designer but is written in code for this example
   WebBrowser browser = new WebBrowser();
   browser.ScriptErrorsSuppressed = true;
   browser.Url = new Uri("https://netflix.com/login");
   browser.DocumentCompleted += Browser_DocumentCompleted;
}

private void Browser_DocumentCompleted(object sender, WebBrowserDocumentCompletedEventArgs e)
{
   var browser = (WebBrowser)sender;
   if (browser.Url.AbsolutePath == "/browse")
   {
      // '/browse' path means that the user is logged in
      browser.DocumentCompleted -= Browser_DocumentCompleted;
      var source = browser.DocumentText;
      //More code folows here
   }
}
```
## 3. Setup Netflix
Now the user has logged in we can get some valuable information

```c#
//Where we left off
var source = browser.DocumentText;

string id = Netflix.GetIdFromSource(source);
CookieContainer container = Netflix.BuildCoockieContainer(browser.Document.Cookie);
```
We now have the two things needed to help Shakti.net authenticate the user and to get User specific Information.
We can now setup Shakti.net
```c#
Netflix _netflix;
private void SetupNetflix()
{
   //Pass the CookieContainer and the user id trough
   _netflix = new Netflix(container,id);
}
```