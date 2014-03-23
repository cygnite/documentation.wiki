## **What is Views ?**

Views are just web pages where your headers,menus,sidebar,contents and footers resides. Since we follow MVC patterns, views neither called directly nor passed any parameters into it, views can be called only via controllers.

In controllers section you found how to create controller and now lets create views and render it via controller.

## **Use Plain PHP or Twig Template**

View are reside into your **apps/views/controller-name-as-directory/your-view-file**. Now use pain php or use twig templates to create your most elegant, awesome view page. Cygnite Framework has built in support of **twig template** engine. Cygnite Framework also shipped with sample view page using plain php and also with [twig template](http://twig.sensiolabs.org/) layouts. Layouts gives you more flexibility to extends its blocks.

## **Simple view page**

### Using Plain PHP : 
If you are using plain php as View then your filename should have prefix .view (welcome.view.php). 

### Using twig template:
Your twig template page should have prefixed with .html.twig (index.html.twig). 

You need to activate template engine in your controller in order to use twig template-

    namespace Apps\Controllers;

    use Cygnite;
    use Cygnite\AbstractBaseController;

    class HomeController extends AbstractBaseController
    {
        //protected $layout = 'layout.main';//By default it will call base layout

        protected $templateEngine = true;

        // you can change default template extension here
        //protected $templateExtension = '.html.twig'; 

        protected $autoReload = true;

        // Activate debugging of your twig template by changing it true or false
        protected $twigDebug = true;


        public function __construct()
        {
             parent::__construct();
        }

        public function indexAction()
        {
             //apps/views/home/index.html.twig
             $this->render('index')->with(array( 'title'=> "Welcome to Cygnite Framework"));
        }
   }

Render view page by render function, for example-

    //apps/views/home/welcome.view.php
    $this->render('welcome')->with(array('name' => 'Cygnite Framework'));// plain php view 

    //apps/views/home/index.html.twig
    $this->render('index')->with(array('name' => 'Cygnite Framework'));// Twig template view 

## **Render view with Twig Layout**

Cygnite Framework has built in support of beautiful, elegant twig template engine. Render your view page with layout. 

    //apps/views/home/index.html.twig

    {% extends 'layout/main/base.html.twig' %}

    {% block title %}
        Cygnite Framework - Simple Crud Operation
    {% endblock %}

    {% block content %}
       Your Contents goes here
    {% endblock %}

    {% block footer %}
       Your footer section if you want to override parent layout
    {% endblock %}

You can find more detail [Documentation of Twig Template](http://twig.sensiolabs.org/documentation)


## **Render view with PHP Layout**

Cygnite Framework also gives you flexibility to render layout template using plain php. You can change it's sections based on your needs. Lets us see how to render template by it's controller. For example-

    $this->createSections(
            array(
               'header'=>'layout:header.view',
               'content'=>'welcome:register.view',
               'footer'=>'layout:footer.view'
            )
    );

    $this->setLayout('layout:admin',
            array(
                'title'=> "Welcome Sanjoy",
                'header_title'=> "Header Page",
                'content_title'=> "Content Page",
                'footer_title'=> "Footer Page"
            )
     );

Here we have rendered admin layout template with it's sections. Remember your template page name should have prefix your-template-name.layout.php. 

Lets create admin template layout to render it.

    <?php $this->renderPartial('@header'); ?>
    <div class="container">
       <div class="container-body" style="margin-left:100px;">
        <?php
          $this->renderPartial('@content'); ?>
       </div>
    </div>
    <?php $this->renderPartial('@footer');  //or $this->renderPartial($this->footer); ?>

Well! We are done. All your sections will render in corresponding place. You can find sample code shipped with skeleton application. Access any class or files as below-

    use Cygnite\Helpers\Assets;
    use Cygnite\Helpers\Url;

    echo Url::getBase(); or Cygnite\Helpers\Url::getBase();
    echo Assets::addStyle('your style sheet url'); 
         or 
    echo Cygnite\Helpers\Assets::addScript('assets/js/cygnite/jquery.js');
  
## **How to access values into view page ?**

    echo $this->author; // You can directly access controller properties into view page.
    echo $this->email;

## **Get view page as string ?**

You can also return your view page as string and store in variable. Pass second parameter as TRUE in render function.

For example
     $this->render('welcome', TRUE);

That's all about views.