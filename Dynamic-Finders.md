Cygnite actively uses active record pattern and its dynamic finders makes it more expresive.

### **Using Dynamic Finders**

Dynamic finders are fully model based, these provides quick and easy way to access your data from table. The finder make use of [__callStatic()](http://in2.php.net/manual/en/language.oop5.overloading.php#object.callstatic) to invoke undefinded static methods via your model. Your model is the access point of dynamic finders. You may wonder by looking at the static syntax of finder methods, but all finder methods are invoked via instance of your model.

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

You may optionally pass order into all() method

    Categories::all(array(
                       'orderBy' => 'id desc')
                    );

### Find first
You can get the first record from your database by your model object.

    $category = Categories::first();
    echo "The first category is :".$category->id;

### Find last
You can get the last record from your database by your model object.

    $category = Categories::last();
    echo "The last category is :".$category->id;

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

### Find records by multiple Columns (Using AND Conditions)

    Categories::findByUserNameAndAuthorAndEmpNumber(array('John', 'Sanjoy Dey', 'Emp10064'));
    #sql 1=> SELECT * FROM `categories` WHERE `user_name` = 'John' AND `author` = 'Sanjoy Dey'
    AND `emp_number` = 'Emp10064';

You can add multiple columns with **AND** conditions using dynamic finders.

### Find records by multiple Columns (Using Or Conditions)

    Categories::findByUserNameOrIsAdminOrEmpNumber(array('Admin', 'Yes', '232')
    #sql 1=> SELECT * FROM `categories` WHERE `user_name` = 'Admin' Or `is_admin` = 'Yes' 
    Or `emp_number` = '232';

### Find records by sql query

    Categories::findBySql("SELECT `category_name`, 'sub_category', 'description' FROM `category_master`");
