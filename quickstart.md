## **Quick Start**

* Install and Configuration
* Creating Controller
* Creating Model
* Creating View
* Routing
* Display Data in View
* Generate Crud 

## **Install and Configurations**

No complicated xml/yaml configuration files. Simply install software via composer latest software, configure your database connection in apps/configs/database.php and you are ready to start your awesome application.

## **Server Requirements**

The Cygnite Framework has a very few system requirements:
    
   * PHP >= 5.3x
   * MCrypt PHP Extension
    
## **Creating Controller**

To get started, there are sample controller available inside apps/controllers directory. You can also create controller. 

Example- 
    
    namespace Apps\Controllers;

    use Cygnite;
    use Cygnite\AbstractBaseController;

    class UsersController extends AbstractBaseController
    {
       public $author = 'Sanjoy Dey';

       public function __construct()
       {
           parent::__construct();
       }

       public function indexAction()
       {
          echo 'Hello World!!';
       }
    }

## **Creating Model**

Cygnite Skeleton application also shipped with sample model into your apps/models/ directory. You can create your model in same directory to inrect with your database. Your model class name should  be StudlyCaps, every model class act as simple orm to map your database tables as objects, Cygnite Model follows activerecord style highly inspired by ruby on rails. Your table name must be lowercase followed by underscore prefix. 

Example- If your table name is > guest_book then your model name should be > GuestBook.
    
    namespace Apps\Models;

    use Cygnite;
    use Cygnite\Database\Schema;
    use Cygnite\Database\ActiveRecord;

    class GuestBook extends ActiveRecord
    {
       /**
        * Your database name goes here
        * @param database 
        */
        protected $database = 'cygnite';

       /**
        * @param $tableName
        * Optional. If you don't provide table name here class will act as database table.
        */
        //protected $tableName = 'guestbook'; 

       /**
        * Primary key of your table
        */
        protected $primaryKey = 'id';

        public function __construct()
        {
            parent::__construct();
        }
   }
 
## **Creating View**

Next, lets create simple view to display our welcome page which is reside in apps/views directory. Example- 
<br>

     <html>
         <body>
            <span style="font-size:15px;">
                 Cygnite Framework Quickstart
            </span>
                 Congratulations !! You have created your first view page.
         </body>
     </html>

You can also create template layout and render the sections into it. Cygnite Framework has built in support for most elegant and powerful twig template engine. For more details check views.

## **Routing**

Cygnite Framework has powerful routing features. You can use routerconfig.php inside your apps directory. Also you can write powerful rest api with simple closure object with routes.php. Cygnite Framework also gives you flexibility to call controller with parameters from your router directly.

Let us create our first routing.

Example -

* routerconfig.php for direct routing. 

    `return array(`<br>
            `'/sayhello/(\w+)/(\d+)'     => 'home.test',`<br>
            `'/blog(/\d{4}(/\d{2}(/\d{2}(/[a-z0-9_-]+)?)?)?)?' => 'home.crons'`<br>
    `);`<br>

* router.php has closure support. 

    `//Before Router Middleware`<br>
    `$router->before('GET', '/.*', function() {`<br>
          `//You can simple route your all request here.`<br>
          `//It will execute before any other routing response`<br>
          `echo "Cygnite Framework has awesome features ";`<br>
          `Router::end();`<br>
    });`   

    `$router->run();`

For brief details please have a look into routing guide. 
 
## **Display data into view**

Let us see how to display data into view. 

    $this->render("welcome")->with(
                               array(
                                    'author'=>$this->author,
                                    'email'=>'sanjoy09@hotmail.com',
                                    'messege' => 'Welcome to Cygnite Framework',
                                   )
    );

You need to assign values to view as by simply passing values to with function. You can get the data into the view (if plain php file used as view) or in layout as follows
 
    echo $this->author;
    echo $this->email;

## **Generating Crud**

Cygnite Cli now makes your job much simpler. You can create simple crud operation via terminal. For more details have a look at Cygnite Cli - Crud Generator


