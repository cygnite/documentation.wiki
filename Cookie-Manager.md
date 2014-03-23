## **Get Cookie Instance**

Get your cookie instance to manipulate cookies. 
For Example :
 
    use Cygnite\Cookie;
    $cookie = Cookie::getInstance(
                      function ($instance) {
                         return $instance;
                      }
              );  
    Or 
    $cookie = Cookie::getInstance();    
 
## **Set Cookie**

Setting cookie is very simply.

    $cookie->setName('cygniteCookie')
           ->setValue('Cygnite Framework Cookie')
           ->setExpire('+1 Days')
           ->setPath('/');
           ->setDomain('www.cygniteframework.com')
           ->setSecure(false)
           ->setHttpOnly(true);
      
    $cookie->save();

## **Get Cookie**

    $cookie->get('cygniteCookie');

## **Check cookie if exists**

    $cookie->has('cygniteCookie') ;

## **Destroy cookies**

Destroy unwanted cookies by cookie name.

    $cookie->destroy('cygniteCookie') ; 