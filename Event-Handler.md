## **Attach a Event**

For Example :
 
    use Cygnite\Base\Events;
 
    $events = new Events();
    $events->attach('beforeSave', 'applyUserDefinedFunction'); 
    or
    $events->attach('afterSave', '\\Apps\\Components\\applyUserDefinedFunction'); 
    or
    $events->attach('afterValidation', '\\Apps\\Components\\General@userDefinedFunction');  
    or
    $events->attach('event', function () {
       echo "Hellow Here.";
    }); 
 
 ## **Trigger Event**

For Example :

    $events->trigger('event');
    or
    $events->trigger('beforeSave');
    or
    //path : apps/components/general.php
    class General 
    {
        public function userDefinedFunction()
        {
           echo "Handle your requests. Triggered by Events"; 
        } 
    }

## **Flush Event**

Provide event name to deattach. If you want to deattach all event then just call flush method. 
For Example :
  
    $events->flush('event'); // flush perticular event.
    or
    $events->flush(); // deattach all events