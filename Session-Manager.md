### **Configuration**

The session configuration is stored in **apps/configs/session.php** file. By default Cygnite uses PHP native session to save session details in file which will work with most of applications.

### **Usage**
    
     use Cygnite\Libraries\Session;

### Storing an value into Session

     Session::instance()->save('key', 'Your Valuue to Store');


### Retrive an value from Session

     echo Session::instance()->get('key');

### Move Session value to trash

* Remove a particular value from session.

        Session::instance()->trash('key');

* Destroy all session values

        Session::instance()->trash();

> Note: We are working on session manager to have much more features into it, in the upcoming releases.
