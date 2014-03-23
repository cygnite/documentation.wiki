## **How to set default Controllers ?**

Set your default controller of your application via configuration in apps/configs/application.php file. For example-

    return array(
               'default_controller'    => 'Home',
               'default_method'        => 'index',
    );

You can also change the default action for your controller with above configuration.

## **Controller**

Controllers are resides in apps/controllers/ directory.

All controllers must have namesapces included at the top of the page and also controller name must be prefixed with the Controller. Every Controllers must extends **AbstractBaseController**. All methods of controllers should have prefixed with Action. 
Example- 
    indexAction

You can import classes by the use of **use keyword** under namespaces. For example let us create a simple controller to render simple view (plain php view page) and see how it is works-

    namespace Apps\Controllers;

    use Cygnite;
    use Cygnite\AbstractBaseController;

    class HomeController extends AbstractBaseController
    {
        public function __construct()
        {
             parent::__construct();
        }

        public function indexAction()
        {
             $this->render('welcome')->with(array( 'title'=> "Welcome to Cygnite Framework"));
        }
    }

Create your view page inside apps/views/welcome.view.php page to render it.
We are done ! Now let us call index action via browser url to view output. 

For example-

    http://www.example.com/cygnite/index.php/home/index

## **Url Rewrite** 

Cygnite Framework shipped with .htaccess to remove index.php from url. If you miss .htaccess in your installation then create one into your root directory-

    <IfModule mod_rewrite.c>
	Options +FollowSymLinks
	RewriteEngine On
	php_value safe_mode off
    </IfModule>

    <IfModule mod_rewrite.c>
	RewriteCond %{REQUEST_FILENAME} !-f
	RewriteCond %{REQUEST_FILENAME} !-d
	RewriteRule ^(.*)$ index.php/$1 [L]	
    </IfModule>

    Order allow,deny
    Allow from all

So you can call same action as follows.

    http://www.example.com/cygnite/home/index

## **How to import Class/Libraries/Helpers/Models into controller ?**

Cygnite Framework makes your work very simple and enjoyable. Your all files are autoloaded, just declare namespace to import your files in runtime. Cygnite Framework using lazy loading concept, so you can declare n number of namespace into your controller, no need to worry about performance, class will get autoloaded once you create object of the class.

For example -
    
    use Cygnite\Libraries\Form;
    use Cygnite\Helpers\Assets;
    use Cygnite\Libraries\Validator;
    use Apps\Models\ShoppingProducts;

That's all about the controllers.