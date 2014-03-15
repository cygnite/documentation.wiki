### **AuthX **
AuthX is authentication component for Cygnite Framework. Now you don't need to register AuthX component to use authentication, just verify components directory registered in **apps/configs/autoload.php** file or not.

    Application::load()->registerDirectories(
        array(
            'apps.controllers',
            'apps.models',
            'apps.components.authx',
            'apps.components.thumbnail',
            'apps.extensions'
        )
    )
    
### **Configuration of Authx component**

Set up your database name,table name and user details, to store in session after user authentication.

For example -
 
    namespace Apps\Components\Authx;

    use Cygnite\Database\ActiveRecord;

    class Identity extends ActiveRecord
    {
        public $userCredentials = array();

        protected $tableName = 'userdetails';

        protected $database = 'cygnite';

       /**
        * Set user details in useCredential array
        *
        */
        public function __construct($credentials = array())
        {
            parent::__construct();
            $this->userCredentials = $credentials;
        }

        public function getDbName()
        {
            return $this->database; // Your database name goes here
        }

        public function getTableName()
        {
           return $this->database;// Your table name goes here
        }

       /**
        * Define your session key and table fields name
        * to store if user authenticated successfully.
        *
        */
        public function getSessionConfig()
        {
           return array(
               'key' => 'validated_user',
               'value' => array('id','username','email')
           );
        }
}
    
### **Authenticate users with AuthX Component**

After setting up the details you need to pass user inputs to be validated into Authx component. On attempt validation it will return you TRUE or FALSE as well as it component will save your user information into the session with key you provided.

    use Cygnite\BaseController;
    use Apps\Components\Authx\Authentication;
    use Apps\Components\Authx\Identity;

 
    $authConfig = new Identity(
            array (
              'username' => 'sanjay',//post values need to be passed for username or email address field
              'password' =>  'password@123', // your password
              //'status' => 1 // optional field to check user authentication
            )
        );

    $auth = new Authentication($authConfig);
    //Set your flash message dynamically if you want to change default success message.
    //$auth->msg = 'Authenticated'; 

    if ($auth->identifyUser() == true) {
        echo $auth->flashMsg;
    } else {
        echo "Not a valid User";
    }

Your user details saved in session. You can access it using session library. You do have access using authentication component.


    echo $auth->username;
    echo $auth->email; 
    ......

> [Note: If you have different field name in your database then please change accordingly in **apps/components/authx/authentication.php** component as well.] 

We are still upgrading the authentication component to add much more features into it.