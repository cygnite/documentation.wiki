## **Routing**

Cygnite framework has powerful routing features which allow you various routing patterns.

The main features of router are -

i.   Static Route Patterns
ii.  Dynamic Route Patterns
iii. Optional Route Subpatterns
iv.  GET, POST, PUT, DELETE, and OPTIONS request methods
v.   Before Route Middlewares
vi.  After Router Middleware (Finish Callback)

## **Where can I define my custom routing ?**

You can define your routing in apps/routerconfig.php and create restful routing in apps/router.php.
Router supports clousers callback. Respond to your router or call controller directly from clouser which allow you to write powerful api.

## **Route Patterns**

Different routing patterns supported by Cygnite router- 

    \d+ = One or more digits (0-9)
    \w+ = One or more word characters (a-z 0-9 _)
    [a-z0-9_-]+ = One or more word characters (a-z 0-9 _) and the dash (-)
    .* = Any character (including /), zero or more
    [^/]+ = Any character but /, one or more

## **Dynamic Routing**

    use Cygnite\Base\Router;
   
    $router = new Router;
    
    $router->get('/hello/(\w+)', function($name) {
            echo 'Cygnite Framework welcome you  ' . htmlentities($name);
            // Call your Home controller and pass arguments
            Router::call('Home.testing', array($name,'Cygnite PHP Framework'));
            Router::end();
    });

    $router->post(
           '/categories/post/',
           function () {
               $client = file_get_contents("php://input");
               var_dump($client);
               Router::end();
     }
    );

> Note: The leading / at the very beginning of a route pattern is not mandatory, but is recommended.

When multiple subpatterns are defined, they resulting route handling parameters are passed into the route handling function in the order they are defined in:

    $router->get(
          '/users/(\d+)/photos/(\d+)', 
          function($userId, $photoId) {
               echo 'User #' . $userId . ', photo #' . $photoId);
          }
    );

## **Optional Route Subpatterns**

Route subpatterns can be made optional by making the subpatterns optional by adding a ? after them. Think of blog URLs in the form of **/blog(/year)(/month)(/day)(/slug)**:.

    $router->get(
             '/blog(/\d+)?(/\d+)?(/\d+)?(/[a-z0-9_-]+)?', 
            function($year = null, $month = null, $day = null, $slug = null) {
               if (!$year) { echo 'Blog overview'; return; }
               if (!$month) { echo 'Blog year overview'; return; }
               if (!$day) { echo 'Blog month overview'; return; }
               if (!$slug) { echo 'Blog day overview'; return; }

               echo 'Blog Post ' . htmlentities($slug) . ' detail';
    });

The code snippet above responds to the URLs **/blog, /blog/year, /blog/year/month, /blog/year/month/day, and /blog/year/month/day/slug**.

> Note: With optional parameters it is important that the leading / of the subpatterns is put inside the subpattern itself. Don't forget to set default values for the optional parameters.

The code snipped above unfortunately also responds to URLs like /blog/foo and states that the overview needs to be shown - which is incorrect. Optional subpatterns can be made successive by extending the parenthesized subpatterns so that they contain the other optional subpatterns: The pattern should resemble **/blog(/year(/month(/day(/slug))))** instead of the previous **/blog(/year)(/month)(/day)(/slug)**:

> Note: It is highly recommended to always define successive optional parameters.

To make things complete use quantifiers to require the correct amount of numbers in the URL:

    $router->get(
           '/blog(/\d{4}(/\d{2}(/\d{2}(/[a-z0-9_-]+)?)?)?)?', 
           function($year = null, $month = null, $day = null, $slug = null) {
                  // ...
           }
    });

## **Before Route Middlewares**

Router supports Before Route Middlewares, which are executed before the route handling is processed. Like route handling functions, you hook a handling function to a combination of one or more HTTP request methods and a specific route pattern.

    $session = new Cygnite\Libraries\Session();

    $router->before(
            'GET|POST', 
            '/admin/.*', 
            function() use($session) {
                
                if (!isset($session->get('user'))) {
                     Cygnite\Helpers\Url::redirectTo('/auth/login');
                     Router::end();
                }
    });

Unlike route handling functions, more than one before route middleware is executed when more than one route match is found.

## **After Router Middleware / Run Callback**

Run one (1) middleware function, name the After Router Middleware (in other projects sometimes referred to as after app middlewares) after the routing was processed. Just pass it along the **$router->run()** function. 

The run callback is route independent.

     $router->run(function() { … });

> Note: If the route handling function has exit then callback won't be run.