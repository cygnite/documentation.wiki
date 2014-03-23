Set up your database connections

Cygnite makes your database configuration extremely simple. It is lazy loaded connections. You can setup your database connections in **apps/configs/database.php**.

For Example :
 
     namespace Cygnite\Database;

     Configurations::initialize(
        function ($config) {
            $config->setConfig(
                array(
                  'db'  => 'mysql://root:@localhost/cygnite?charset=utf8',
                  'db1' => 'mysql://root:password@localhost/search_engine?charset=utf8',
                )
            );
        }
     );

In the above configuration the "db" is the default connection. Don't worry about the application performance, all connections are lazy loaded, untill you create an object of model class, the connection will not be active. You will enjoy working with the Cygnite ActiveRecords.