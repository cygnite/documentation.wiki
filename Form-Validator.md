## **Get Form Validator Instance**

Validating your form inputs are very simple and expresive. Get your validator instance, set rules, run validator, that's all. Your job done.

For Example :
 
    use Cygnite\Libraries\Validator;
 
    $input = Input::getInstance(
                  function ($instance) {
                    return $instance;
                  }
    );

    $validator = Validator::instance(
                               $input,
                               function ($validate) {
                                    ..................
                               }
                 );

## **Add Rules to Validator**

Set validation rules to validator and run to validate form. 
For example-

    $validator = null;
    $validator = Validator::instance(
                              $input,
                              function ($validate) {
                                  $validate->addRule('username', 'required|min:3|max:5')
                                           ->addRule('password', 'required|is_int|valid_date')
                                           ->addRule('phone', 'phone|is_string')
                                           ->addRule('email', 'valid_email');
    
                                  return $validate;
                              }
                 );

## **Validate your input**

    if ($validator->run()) {
         echo 'Validate succesfully';
         // Do something  
    } else {
         show($validator->getErrors());
    }

## **Get validation errors**

You can access the validation errors as array as well as single string.

For Example : 

i. Get all the errors as array.
    show($validator->getErrors()); 

ii. Get all the errors as saparately.

        echo $validator->errors['usernameerror'];
        echo $validator->errors['phoneerror'];

You will find much more in next version of Cygnite framework.
