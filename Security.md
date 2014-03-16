The aim of Cygnite Framework is to make your application secure. You do not need to worry, all your POST, GET, COOKIE values are sanitize internally. Everything has been configured for you out of box.

### **Sanitize your string**

Cygnite Framework sanitize, and do cross site filtering (XSS) recursively with single method sanitize()

     $security =Security::instance(
           function ($instance) {
                return $instance;
           }
        );

      $security->sanitize("Your Data to Sanitize");

If you perticularly want to remove javascript protocols from your string -
     
      $security->removeJavaScriptProtocols();
