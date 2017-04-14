# Basic Routing
By default routes are defined in ```/app/routes.php``` which is included by ```/app/app.php``` before ```App::run()```.

Routing is done in the manner of Laravel to minimize learning curve. The simplest route ever is:
```php
Route::add('foo',function(){
});
Route::add('foo','MyController@method'); //MyController will be searched under \App\Controller namespace
```
You can define route input parameters in route path string using ```{``` and ```}``` symbols:
```php
Route::add('foo/{bar}',function($bar){
    echo $bar;
});
```
For example if incoming path is ```foo/17``` than this route will be activated and callback function will echo ```17```.

# Routing specific HTTP request types

Router can only accept specific type of HTTP requests only for specific route, currently we support ```GET```,```POST```,```PUT```,```DELETE```,```PATCH```:
```php
    Route::get('blog','Blog@index');
    Route::get('blog/{article}-{*}','Blog@article'); //This will accept blog/17-my-first-article
    Route::put('blog','Blog@add');
    Route::post('blog','Blog@save');
    Rotue::delete('blog/{article}','Blog@delete');
```
In difference ```Route::add($path,$callback)``` accepts all methods.

# Type hinting route parameters
```Route::add($path,$callback)->where($parameter,$type)``` defines route parameter type:
```php
Route::add('location/{lat};{long}',function($lat,$long){

}->where('lat',Input::FLOAT)->where('long',Input::FLOAT);
``` 
This route will accept urls like ```location/42.15;32.44```.

Available input types:
```php
//Basic
Input::INT //Same as Input::INTEGER
Input::FLOAT
Input::BOOL //Same as Input::BOOLEAN, accepts 1,0,true,false,True,False,TRUE,FALSE

//Misc
Input::EMAIL

//Custom
Input::CUSTOM //Needs specifieng REGEX pattern

//Default is:
Input::STRING
```
Custom pattern
```php
    Route::add('foo/{bar}',function($bar){})->where('bar',Input::CUSTOM,'[a-z]');
```

# Routing to controllers
```php
#file: /app/src/Controller/fooController.php
namespace \App\Controller;

class fooController
{
    public function fooMethod($bar)
    {
        View::render ('foo',['bar'=>$bar]);
    }
}
```

To route to this controllers method we route:

```php
    Route::add('foo/{bar}','fooController@fooMethod');
```

# Named routes

We can define name of route to access later:

```php
    Route::add('foo/{bar}/{baz}','fooController@fooMethod')->name('foo');
```

```php
   Route::url('foo',['bar'=>'value1','bath'=>'value']);
```

Will generate url ```/foo/value1/value2``` for named route ```foo```. 

# Generating URLs to routes

```Route::url()``` generates URL to route. Typical URL contains locale code and path of route:
```[lang]/[path/to/route]```. Note that if app has not defined a locale than route urls will not contain locale part. ```Route::url()``` automatically prepends active locale to url and you must not include it in route path. 

```Route::url($path)```
```php
    # foo/{bar}/{baz}
    Route::url('foo/value1/value2');
```

```Route::url($name,$args)```
```php
    # foo/{bar}/{baz}
    Route::url('foo',['bar'=>'value1','foo'=>'value2']);
```
```Route::url($name,$args,$locale)```
```php
   # foo/{bar}/{baz}
   Route::url('foo',['bar'=>'value1','foo'=>'value2'],'en');
```

```Route::url($name,$locale)```
```php
    # foo/{bar}/{baz}
    Route::url('foo/value1/value2','en');
```