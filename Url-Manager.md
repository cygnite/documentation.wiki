### How to get Url Segment ?

Get your url segments as below-

     http://www.cygniteframework.com/projects/index.php/users/list/23
     http://www.cygniteframework.com/projects/users/list/23

     use Cygnite\Helpers\Url;
     echo Url::segment(2);

Cygnite Framework always counts from your front controller "index.php". It counts if index.php is available in url else from your root path. The above url segment will print "list" as result.

### Getting base path of application ?

Cygnite Framework even don't care whether you have set base path or not, it will guess your base path and set up for your application. Get your application base path as below. 

      use Cygnite\Helpers\Url;
      echo Url::getBase();

It returns http://www.cygniteframework.com/projects/ as result.

### Redirecting to another page

Redirect one page to another page-

     use Cygnite\Helpers\Url;
     Url::redirectTo('Your Url to redirect');

### How to refresh/reload the Page ?

With the same above redirectTo() method you can reload your page.

     use Cygnite\Helpers\Url;
     Url::redirectTo('users/names','Refresh');

### How to encode the url ?

Use encode() function to encode your url.

     use Cygnite\Helpers\Url;
     Url::encode('your-url-to-encode');

### How to decode the url ?

Use decode() function to decode your encoded url.

     use Cygnite\Helpers\Url;
     Url::decode('your-url-to-decode');
