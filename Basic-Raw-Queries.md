### What Database Driver Cygnite Supports ?

Cygnite Framework query builder currently supports MySql database as default. Since we are using PDO as database layer, you can also write raw PDO prepare queries to handle other database queries. We are actively working on query builder to support other databases as well. 

### How to write raw queries ?

Cygnite Framework allows you to write your own raw queries alongside query builder. Before executing queries we need to setup database configurations. Setup your database configuration in **apps/configs/database.php** file. You need to provide your database connection name and primary key in model, Let  ActiveRecord to know against which database you want to run queries. 
Let us see now how to fetch data using raw queries. 

     // Return mulltiple users from table
     public function getUsers()
     {
         return $this->query("SELECT * FROM `guest`")->getAll(\PDO::FETCH_ASSOC);
     }

     public function getUser()
     {
         return $this->query("SELECT * FROM ".$this->tableName)->fetch();
     }
    
     public function save()
     {
         return $this->query("Your INSERT query")->execute();
     }

### Call your model function using it's object-
     
     use Apps\Models\Users;

     $users = new Users();

No need to worry Cygnite will autoload all your models in runtime, so just create an object and concentrate on doing your application stuffs. Similarly you can execute your insert, update, delete queries using query() function.

You can also take a advantage of all PDO methods by using **$this->pdo** inside your model function and run queries.
