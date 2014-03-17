* Query Builder
* Dynamic Finders
* Create
* Read
* Update
* Delete

### **Basic CRUD**

[ CRUD defined by Wikipedia:](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete)

CRUD is the day to day task for every developers. Writing queries and running against database may be painfull some point of time for developers, where Cygnite Framework takes your all pain and provides you covinient way of running database queries with active record and Query builder. Cygnite Framework makes your Create, Read, Write, Delete extremely simple and expressive.

***

### **Create or Save Records into database**

This is where Cygnite makes your job so simple, it follows activerecord style. Every model class act as a database table object. Save records into a table using instance of your model. Here we register a new user for our blog by simply instantiating a object of Users model and finally save it into table.

     use Apps\Models\Users;

     $user = new Users();
     $user->first_name = 'Sanjoy';
     $user->last_name = 'Dey';
     $user->email_address = 'sanjoy09@hotmail.com';
     $user->gender = 'Male';
     $user->save();

The above code is equivalent of writing -

      #sql => INSERT INTO `users` (first_name, last_name, email_address, gender) VALUES('Sanjoy', 'Dey', 'sanjoy09@hotmail.com', 'Male');

Is it n't much easier to records into database.

> We recommand to have auto increment primary field name as 'id'. Get the last inserted id by your user object "**$user->id;**";


***

### **Read or Select From Table**

Retrieving rows from a table is very easy and expressive using Cygnite Dynamic finders. 

### **Using Dynamic Finders**

Dynamic finders are fully model based, these provides quick and easy way to access your data from table. The finder make use of [__callStatic()](http://in2.php.net/manual/en/language.oop5.overloading.php#object.callstatic) to invoke undefinded static methods via your model. Your model is the access point of dynamic finders. You may wonder by looking at static syntax of finder method, but all finder method invoked via instance of your model.

### Fetch All data From Table

Consider your model called Categories.

    namespace Apps\Models;

    use Cygnite;
    use Cygnite\Database\Schema;
    use Cygnite\Database\ActiveRecord;
     
    class Categories extends ActiveRecord 
    {
         //your database connection name
         protected $database = 'cygnite';

         protected $primaryKey = 'id';

         public function __construct()
         {
             parent::__construct();
         }
     }

### Fetch all records from using Categories model. 
  
     Categories::all();

Equivalent of writing sql query -
     #sql => SELECT * FROM `categories`;

You may optionally pass order by into all() method

    Categories::all(array(
                       'orderBy' => 'id desc'
    ));

### Find by primary key
 
Select a single record using primary key.

    Categories::find(20);
    #sql => SELECT * FROM `categories` WHERE `id` = 20;

### Find records by Column

Cygnite Dynamic finders also allow you to find records by column. 

    Categories::findByFirstName('Sanjoy');
    #sql 1=> SELECT * FROM `categories` WHERE `first_name` = 'Sanjoy';

    Categories::findByEmailAddress('sanjoy09@hotmail.com');    
    #sql 2=> SELECT * FROM `categories` WHERE `email_address` = 'sanjoy09@hotmail.com';

> [Note: Your table fields should be prefixed with underscore and while accessing dynamic finders it should be **StudlyCaps**. findBy...() followed by column name. We are adding more features into finder methods to make your job much simple.]

### Query Builder 

Select perticular collumns or all collumns of table with single line of code.

     $data = $this->select('first_name,last_name,email_address')->findAll();
     or
     $data = $this->select('*')->findAll();

### **Using Where Condition**

Single where does multiple tasks. For example - 

Using Single Where condition

      $this->where('name', 'Sanjoy', '=');
      #sql => WHERE `name` = 'Sanjoy';

### Using multiple where conditions with AND -

      //Where with AND conditions
      $where = array(
                   'name =' => 'Sanjoy',
                   'id >'  =>  '4'
             );
      $this->where($where);
      #sql => WHERE `name` = 'Sanjoy' AND `id` > 4;

      $whereAnd = array(
                      'entry_date LIKE'  => '%2013-08-23%',
                      'name ='           => 'Sanjoy'            
                 );
      $this->where($whereAnd);
        
      $whereLike = array(
                  'name LIKE' => '%Cygnite',
                  'comment LIKE'    => '%ORM%'            
               );
      

      $whereDate = array(
                  'entry_date >=' => '2013-08-24 05:00:00',
                  'entry_date <=' => date('Y-m-d'),            
               );
      $this->where($whereDate);
      #sql => WHERE `entry_date` >= '2013-08-24 05:00:00' AND `entry_date` <= CURDATE();

### Using Where In

      $whereIn = array(
                  'name IN' => '#"Cygnite","Orm","ActiveRecord"',            
                 );

      $this->where($whereIn);
      #sql => WHERE `name` IN ('Cygnite', 'ORM', 'ActiveRecord');

> [Note: Limitation - Single condition cannot pass as array format into where condition. It will give unknown result.]

### Using Order By

     $this->orderBy('id','DESC');

### Using Group By

     $this->groupBy(array('name'));

Group By with multiple fields-

     $this->groupBy(array('name','id'));

### Limit Your Queries

     $this->limit(3);
     #sql => LIMIT 0,3

     $this->limit(1,3);
     #sql => LIMIT 1,3

All together in a single line

You can now execute queries in a single line something like this. 

      $this->select("first_name, last_name, email_address")
           ->where($where)
           ->groupBy(array('name'))
           ->orderBy('id','DESC')
           ->limit(3)
           ->findAll();

### Resultset types-

By Default Cygnite active record will return you results as object format. You can also get the results as different ways simply passing type into your findAll() method. Currently there are GROUP, BOTH, JSON, ASSOC, OBJ, COLUMN different types are supported by activerecord.

For example- 
$this->select('*')->findAll('JSON');

> [Note: $this can be used only if you are building query inside in your model class. If you are trying to access query builder from controller then you need to create an model instance to access fluent query builder.]


***


### Updating Record in a Table

We access model instance to update records in an table. Its very simple than you think. It works similar as INSERT/ Create works.

     use Apps\Models\Users;

     $user = Users::find(20);
     
     $user->first_name = 'Shane';
     $user->last_name = 'Watson';
     $user->email_address = 'shanewatson@gmail.com';
     $user->gender = 'Male';
     $user->save();

You will still have last id echo $user->id; //20


***

### Delete 

**Deleting a record in a Table**-
      
     use Apps\Models\Users;

     $user = new Users();
     $user->trash(23);

**Deleting multiple records from Table** -

     $user->trash(array(21,22,23,34), true);

We are still under active development to reduce your pain and we will bring much more features.