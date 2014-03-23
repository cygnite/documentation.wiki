### **How to display formated output ?**

If you want to debug and view array values as formated output, use show function. Simply pass array into it. 

For example-

    show($resultArray);

If you don't want to process after displaying output than simply pass second parameter as exit.

    show($resultArray,'exit');

### Get Days Difference
   
     use Cygnite\Helpers\Helper;
     echo Helper::daysDiff($date);

By default it will take the current date and subtract with given date.

### Split your string as array

    use Cygnite\Helpers\Helper;
    Helper::stringSplit("Hello World", " "); // By default it will split by dot(.)

