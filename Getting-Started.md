## 1. Add Shakti.net to your project

This can be done by either adding  the dll or installing the nuget package
```nuget
PM> Install-Package NetflixShakti.net
```
## 2. Login to Netflix
To log into Netflix we first have to ask the user's credentials, hereby we can log them into their account.
The `Login` method is a static method that returns a instance with type `Netflix`.
```c#
public Netflix _netflix;

public async void Login(string email, string password)
{
  _netflix = await Netflix.Login(email,password);
}
```

## 3. Get User Info

