Set up your database connections

Cygnite makes your database configuration extremely simple. It is lazy loaded connections. You can setup your database connections in **apps/configs/database.php**. Setting up multiple database connections very easy.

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

Above configuration "db" is default connection. Don't worry about application performance, all connections are lazy loaded, untill you create a object of model class connection will not be active. You will enjoy 
working with ActiveRecord models.