## When to use?
Session class can be not used at all there are only 3 cases when this class usage is recommended:
1. Avoiding writing your own session initialization code and pitfalls related it and just using ```Session::open()``` to init session.
2. Using ```Session::setPrefix()``` to isolate your app data from some other code operating under same session id (There are other isolation options see ```Session::setName($myAppsSessionName)```).

### Basic setup
Here goes what you can do before opening session:

#### Session Name
So basically when you need to avoid other apps working under same session id under same domain setting session name is common recommended practice:
```php
Session::setName("myApp1");
//This will not start new session
//But will markdown that next Session::open will use this session name
```
Then under same domain you can have ```Session::setName("myApp2")``` and they will never share session data.
Best place for this is ```/app/before.php```.

* NOTE 1: By default php session id does not have name. 
* NOTE 2: By default php session is stored in cookie under key PHPSESSID
* NOTE 3: If you open session by a custom name the name is used instead of PHPSESSID. Which gives possibility to have many parallel sessions under same domain for same client browser.

#### Session ID
If you are writing some API which is passed session id not from cookies but from some variable than you can init session with your custom session id.
```php
Session::setId($_REQUEST['session_id']);
//This will not start new session either but next Session::open() will use this id
```
Best place for this is ```/app/before.php```.

#### Opening Session
After you have set name and id or not have them at all you can open session by:
```
Session::open();
```
You can also open session with custom id directly by calling:

```php
Session::open($myCustomSessionId);
```

Best place for this is ```/app/before.php```.

#### Setting prefix
Setting session prefix can be done anywhere but best place for it is in ```/app/before.php``` before session open.
```php
Session::setPrefix('myCustomNamespace');
```
After this all keys which are set using ```Session::set()`` and ```Session::get()``` will be stored under like: ```$_SESSION['myCustomNamespace']['key1']```.

Setting and getting:
```php
Session::set('key','value');
Session::get('key','default'); //if key is not set will return 'default'
Session::all(); //returns all session variables under app's prefix
Session::remove('key');
Session::clean(); //removes all session variables under app's prefix
```

Session variable grouping effect:
```php
Session::set('aaa.key1','value1');
Session::set('aaa.key2','value2');
Session::set('aaa.key3','value3');
Session::set('bbb.key1','value1');

$values = Session::all('aaa.');
//In values we have ['aaa.key1'=>'value1','aaa.key2'=>'value2','aaa.key3'=>'value3']

Session::clean('aaa.'); //Will remove 'aaa.key1','aaa.key2' and 'aaa.key3' from session

//Where 'aaa.' is just a string prefix and could be anything like ending on any symbol.
```


Closing session
```php
Session::close(); //Will close session and session data will be available for next Session::open
```

Destroy session
```php
Session::destroy(); //will close and delete session
```