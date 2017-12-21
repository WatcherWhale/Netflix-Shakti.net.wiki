## 1. Add Shakti.net to your project

This can be done by either adding  the dll or installing the nuget package
```nuget
PM> Install-Package NetflixShakti.net
```
## 2. Get user credentials
Because the Shakti api is user specific you n
```c#
public Netflix _netflix;

public async void Login(string email, string password)
{
  _netflix = await Netflix.Login(email,password);
}
```