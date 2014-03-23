### **Encryption Configuration**

Set your encryption key in **apps/configs/application.php** file. By default we have encryption key set in config, you can also change it-

    return array(
         'cf_encryption_key'  => 'cygnite-shaXatB.............59c4mrez',
    );

> Note: You must have mcrypt extension installed in your system to use encryption and session library.

### **How to encrypt sting ?**

Cygnite Framework have built-in mechanism to make your data secure. You can able to encrypt your string as below-
   
    use Cygnite\Libraries\Encrypt;

    $mystring = Encrypt::instance()->encode("Encrypt my string as secure format");

### **How to decrypt sting ?**

Decrypt your encrypted string as below-

    use Cygnite\Libraries\Encrypt;

    echo Encrypt::instance()->decode($myEncryptedString);

Encryption class is used to encrypt session details, which also depends on your **salt key** configured inside application.php file.