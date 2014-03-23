### **Form Builder**

Dealing with html form is one of the day to day and challenging task for a developer. Cygnite Framework gives you flexibility and easy way to build forms with most elegant syntax.

### **Create a Simple Form**

You can build your amusing forms inside controller and pass the object into your view. Suppose if you want to build a contact us form with contact information, also with add/edit functionalities where Cygnite Framework gives you flexibility to build forms in two different way.

* Get the form instance and add elements to it, create your form. 
  1. Build Form without Closure.
  2. Build Form using Closure.
* Create an array of elements and pass to closure to create your awesome form.

1. **Build Form without Closure**

         use Cygnite\Libraries\Form;

         $form = Form::instance()
                ->open(
                    'contact',
                    array(
                        'method' => 'post',
                        'action' => Url::sitePath('contact/add'),
                        'role' => 'form',
                        'style' => 'width:500px;margin-top:35px;float:left;'
                    )
                )
                ->addElement('label', 'Name', array(
                    'class' => 'col-sm-2 control-label',
                    'style' => 'width:37.667%;'
                ))
                ->addElement('text', 'user_name' , array(
                    'value' => '',
                    'class' => 'form-control'))
                ->addElement('label', 'Email Address', array('class' => 'col-sm-2 control-label'))
                ->addElement('text', 'email_address', array(
                    'value' => '',
                    'class' => 'form-control'))
                ->addElement('submit', 'btnSubmit', array(
                    'value' => 'Save',
                    'class' => 'btn btn-primary',
                    'style' => 'margin-top:15px;'
                )
                )
                ->close()
                ->createForm();
         echo $form->getForm();
     
2. **Build Form using most expresive syntax.**

         $form = Form::instance(
             function ($instance) {
               return $instance->open(
                    'users',
                    array(
                        'method' => 'post',
                        'action' => Url::sitePath('welcome/upload'),
                        'enctype' => 'multipart/form-data'
                    )
                  )
                  ->addElement('label', 'Name', array(
                    'class' => 'col-sm-2 control-label',
                    'style' => 'width:37.667%;'
                    ))
                  ->addElement('text', 'user_name' , array(
                    'value' => '',
                    'class' => 'form-control'))
                  ->close()
                  ->createForm();
             }
         );

         echo $form->getForm();

### **Build Form with array of elements.**

    $elements = array(
            array(
                'Name' => array(
                    'class' => 'text-box',
                    'type' => 'label',
                ),
                'name' => array(
                    'value' => 'Cygnite Framework',
                    'class' => 'text-box',
                    'type' => 'text',
                ),
                'Email' => array(
                    'class' => 'text-box',
                    'type' => 'label',
                ),
                'email-address' => array(
                    'value' => 'sanjoy@hotmail.com',
                    'class' => 'text-box',
                    'type' => 'text',
                ),
                document' => array(
                    'class' => 'text-box',
                    'type' => 'file',
                ),
                'submit' => array(
                    'value' => 'Submit',
                    'type' => 'submit',
                )
            )
        );

     $form = Form::instance(
            function ($instance) use($elements) {
                return $instance->open(
                    'users',
                    array(
                        'method' => 'post',
                        'action' => Url::sitePath('welcome/register'),
                        'enctype' => 'multipart/form-data'
                    )
                )
                ->addElements($elements)
                ->close()
                ->createForm();
            }
        );

     echo $form->getForm();

### **Create Other HTML Elements**

Similarly you can render other html fields, you have to provide your form field type in order to render.

For example -

If you want to render other html elements simply pass first parameter as **type of the element** (addElement()) or If you are using array of element then pass as type as below-

### **Checkbox** -
     ->addElement('checkbox', 'user_name' , array(
                    'value' => '',
                    'class' => 'form-control'))

### **File** -

     $elements = array('document' => array(
                    'class' => 'text-box',
                    'type' => 'file',
                ));
Create multiple number of array of elements and pass into addElements() to render the form.

     ->addElements($elements)
     
### **Radio** -
     ->addElement('radio', 'gender' , array(
                    'value' => '',
                    'class' => 'form-control'))
      or 
     'gender' => array(
                    'class' => 'text-box',
                    'type' => 'radio',
                )

