### Introduction

Cygnite provide a simple and flexible way to build your database database scheme. Currently schema builder supports wide used open source database mysql. Schema builder reduce all your pain of writing raw queries. 
Cygnite Schema builder also used for Database **[Migration](https://github.com/cygnite/documentation/wiki/Migrations)**.

### Create a Table 

Closure used to create a new database table. Schema will create a Table if not exists. 

     use Cygnite\Database\Schema; 

     Schema::getInstance(
	$this,
	function ($table) {
	/**
         * Override table name . By default schema will take your model name as table,
	 * Optionally you can overwrite table name here.
	 *  $table->tableName = 'users'; 
	 */
	 $table->create(
		    array(
		    array('name'=> 'id', 'type' => 'int', 'length' => 11,
			'increment' => true, 'key' => 'primary'),
			array('name'=> 'username', 'type' => 'string', 'length' =>100),
			array('name'=> 'password', 'type' => 'string', 'length'  =>16),
			array('name'=> 'country', 'type' => 'string', 'length'  =>20),
			array('name'=> 'city', 'type' => 'string', 'length'  =>16, 'null'=> true),
			array('name'=> 'is_admin', 'type' => 'enum', 'length'  =>array('yes', 'no')),
			array('name'=> 'price', 'type' => 'decimal', 'length'  =>'10,2'),
		        array('name'=> 'depth', 'type' => 'float', 'length'  =>'10,2'),
			array(
			      'name'=> 'created_date',
			      'type' => 'datetime',
			      'length'  =>"DEFAULT '0000-00-00 00:00:00'"
			),
			array('name'=> 'rise_time', 'type' => 'time'),
			array('name'=> 'time', 'type' => 'timestamp',
			'length'=> "DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP"
			),
		   ),
		   'InnoDB',
		   'latin1'
		)->run();
	      } 
          ); 

### Has Table 

     if ($table->hasTable()->run()) {
         echo "Table exists";
     }

### Column exists

     $table->hasColumn('user_details')->run();

### Renaming Table

     $table->rename('users_category');

### Add Columns

     $table->addColumn(
                    'features',
                    'varchar(100) NOT NULL'
                )->run();

### Add Column After

     $table->addColumn(
                    'description',
                    'varchar(100) NOT NULL'
                )->after('features')->run();

### Drop Single Column

     $table->dropColumn('features')->run();

### Drop Multiple Columns

     $table->dropColumn(array(
                          'features',
                          'user_detail',
                          'status'
                      )
                  )->run();

### Add Primary Key

     $table->addPrimary('id')->run();

### Add Multiple Column As Primary Key

      $table->addPrimaryKey(
                    array(
                        'id', 'some'
                    )
                )->run();

### Add Unique Key

     $table->unique('sunrise')->run();

### Add Multiple Columns As Unique Key

     $table->unique(array('depth','rise'), 'users')->run();

### Drop Unique Key

     $table->dropUnique('users')->run();

### Add And Drop Index Key

    $table->index('is_admin')->run();
    $table->dropIndex('is_admin')->run();

### Drop Table

    if ($table->drop('users')->run()) {
        echo "Table dropped";
    }

That's all about the schema builder. Simply run and enjoy building table schema. You will find much more features in next release. Stay connected.





     
