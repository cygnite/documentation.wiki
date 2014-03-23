Input Instance

Cygnite Framework takes all your pain and make your job simple. Accessing your post inputs are very easy and don't worry about security, Cygnite escapes your string internally. Create Input instance to retrive user inputs. 

For Example :

 
    use Cygnite\Input;
    $input = Input::getInstance(
         function ($instance) {
           return $instance;
         }
     );  
 Or 
    $input = Input::getInstance();     

## Determine your post value existence

 Verify your have post values or not.

    if ($input->hasPost('btnSubmit') == true)  {
      ................
    }  

## **How to retrieve all post values ?**

### Retrive particular field value

    if ($input->hasPost('btnSubmit') == true)  {
        echo $input->post('author'); // Sanjoy Dey
    }

### or If you want to retrieve array field value
 
    if ($input->hasPost('btnSubmit') == true)  {
        echo $input->post('author.name'); // Sanjoy Dey 
    }  
  
Above code give you the result of $_POST['author']['name'];

> [Note: Cygnite Framework allows you to retrieve till second level post array value as above.]

## **Retrieve only needed input**

Framework also allow you to remove unwanted post value from the array as follows.

    if ($input->hasPost('btnSubmit') == true)  {
        show($input->except('address')->post()); // Gives you all post values except "address" field. 
    }    