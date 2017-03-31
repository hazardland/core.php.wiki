# Configuration
In ```/app/config/[env]/config.php``` we define database connection:
```php
Database::add (
    'mysql:host=127.0.0.1;dbname=test;charset=utf8', //dsn
    'root', //user
    '', //password
    [\PDO::ATTR_ERRMODE=>\PDO::ERRMODE_EXCEPTION, \PDO::ATTR_EMULATE_PREPARES=>false], //options
    'default' //name
);
```
Connection definition does not open actual connection to database. Connection is open only then when database connection is requested for usage for the first time.

# Usage
```php
$result = Database::get()->query("SELECT 1");
```
```Database:get()``` returns ```PDO``` object. So everything you did after ```$dbh = new \PDO(...)``` with ```$dbh``` you can do the same after ```Database::get()->```.

# Security
Always rely on actual database engine prepared statements. To enable real database prepared statements define connection with parameter ```PDO::ATTR_EMULATE_PREPARES=>false```.

To enable PDO exceptions add ```\PDO::ATTR_ERRMODE=>\PDO::ERRMODE_EXCEPTION``` to connection parameters.

When you have user input or some saspicius variables in query always use PDO::prepare() method like in following example:
```php
$query = Database::get()->prepare('SELECT id FROM users WHERE email=:email');
$query->bindParam(':email', $_REQUEST['email']);
try
{
    if ($query->execute())
    {
        $result = $query->fetch();
        if (is_object($result) && $result->rowCount())
        {
            foreach ($result as $row)
            {
                ...
            }
        }
    }
}
catch (\PDOException $e)
{
    ...
}
```

# Handling multiple connections
You can have more than one database connections at once of course for this in config file ```app/config/[env]/config.php```:
```php
Database::add (
    'mysql:host=dbhost1;dbname=test;charset=utf8', //dsn
    'root', //user
    '', //password
    [\PDO::ATTR_ERRMODE=>\PDO::ERRMODE_EXCEPTION, \PDO::ATTR_EMULATE_PREPARES=>false], //options
    'db1' //name
);

Database::add (
    'mysql:host=dbhost2;dbname=test;charset=utf8', //dsn
    'root', //user
    '', //password
    [\PDO::ATTR_ERRMODE=>\PDO::ERRMODE_EXCEPTION, \PDO::ATTR_EMULATE_PREPARES=>false], //options
    'db2' //name
);
```
Later you can access them by:

```php
Database::get('db1')->query(...);
Database::get('db2')->query(...);
```

By default first added connection is default and does not need to specify name in ```Database::get()``` so in this case ```Database::get('db1')``` returns same connections as just ```Database::get()```.

To set another default database:
```php
Database::setDefault('db2');
Database::get(); //now it returns db2 if name is not specified
```