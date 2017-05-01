core.php is a PHP framework which aims to provide only minimal set of tools for rapid web app development. To minimise learning curve core.php tries to support Laravel class and method naming in most cases but as mentioned above there are no many cases at all.

Basically framework covers Routing, Filters(For limiting route access), Localisation, Cache, Session, Database and View but only with as few things as possible. 

Framework by itself is a module which can be used alongside other modules in app. To have blank app using this framework check https://github.com/hazardland/app.php (Dont forget to clone it with option --recursive as it contains at least 1 submodule - core.php)

Before articles about framework concepts are finished we can really talk how simple tools does framework provide:

* Database class is only used to define lazy connections in config and lazy connections are opened only then when first query occurs, Minimising connection usage time dramatically in some scenarios.

* Cache is used to have common cache access functionality in code while giving ability to change cache drivers without touching its usage.

* Session class is avoiding you session open routines and giving as bonus extra usefull couple of methods like getting default value if session key is not set or like setting prefix for applicaiton (if session name is not enough for you or if same session id is shared between apps).

* Localisation is just defining locale codes and automatically having localised urls alongside translation dictionary (or even totally localised views?)

* Routing is like just basic Laravel routing even simplified so there is almost nothing to learn new.

* Filters are callback functions which are defined once via Route::filter and than assigned to single route or route groups. For example if you create filter for authorized users than you can assign it to routes to limit it only to authorized users.

* Controllers are just regular classes under App\Controller namespace.