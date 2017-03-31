# Defining locales
You can define locales in ```/app/before.php``` as it is included before ```App::run()```. Defining locales in ```/app/config/[env]/config.php``` is not good idea because you might have ```/app/config/localhost/config.php``` and ```/app/config/production/config.php``` and you will have add same lines of code for locale definitions in both files however in some scenarios you can behave like that also but prefered file for locale definition is ```/app/before.php```.

To define locale use ```App::addLocale($locale)```:
```php
# /app/before.php
App::addLocale('en');
App::addLocale('fr');
```
By default first defined locale is default but you can make second locale default if you wish:
```php
App::addLocale('en');
App::addLocale('fr',true); //Second parameter 'true' makes 'fr' default locale
```

# Getting app's current active locale:
```App::getLocale()``` returns current active locale:
```php
$locale = App::getLocale();
```
```App::isLocale($locale)``` checks if passed locale is active:
```php
if (App::isLocale('en'))
{
   //'en' is current active locale
}
```
```App::locale()``` is short version of both above functions and returns current active locale without parameter. Also checks if ```App::locale($locale)``` is active with parameter:
```php
$locale = App::locale();
if (App::locale('en'))
{
    //current locale is 'en'
}
```

# Setting active locale
By default ```App``` sets active locale based on route but if you want at some point set active locale from your code you can use ```App::setLocale($locale)```:

```php
App::setLocale('fr');
```
Note that if ```$locale``` was not already defined ```App::setLocale($locale)``` will set app's default locale as current locale.