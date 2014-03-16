### **Encryption Configuration**

Set your encryption key in **apps/configs/application.php** file. By default we have encryption key set in config, you can also change it-

    return array(
         'cf_encryption_key'  => 'cygnite-shaXatB.............59c4mrez',
    );

> Note: You must have mcrypt extension installed in your system to use of encryption as well as session library.

### **How to encrypt sting ?**

Cygnite Framework has built in mechanism to make your data secure. You can able to encrypt your string as below-
   
    use Cygnite\Libraries\Encrypt;

    $encrypt = new Encrypt;
    $mystring = $encrypt->encode("Encrypt my string as secure format");

### **How to decrypt sting ?**

Decrypt your encrypted string as below-

    use Cygnite\Libraries\Encrypt;

    $encrypt = new Encrypt;
    echo $encrypt->decode($myEncryptedString);

Encryption library also used to encrypt session details which is depends on your salt key in application.php file.