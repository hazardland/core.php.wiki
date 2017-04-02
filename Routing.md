#Basic Routing
Routing is done in the manner of Laravel to minimize learning curve. The simplest route ever is:
```php
Route::add('foo',function(){
});
Route::add('foo','Controller@method'); //Controller will be searched under \App namespace
```
You can define route input parameters in route string using ```{``` and ```}``` symbols:
```php
Route::add('foo/{bar}',function($bar){
    echo $bar;
});
```
For example if incoming path is ```foo/17``` than this route will be activated and callback function will echo ```17```.

Router can only accept specific type of HTTP requests only for specific route, currently we support ```GET```,```POST```,```PUT```,```DELETE```,```PATCH```:
```php
    Route::get('blog','Blog@index');
    Route::get('blog/{article}-{*}','Blog@article'); //This will accept blog/17-my-first-article
    Route::put('blog','Blog@add');
    Route::post('blog','Blog@save');
    Rotue::delete('blog/{article}','Blog@delete');
```
In difference ```Route::add($path,$callback)``` accepts all methods.
