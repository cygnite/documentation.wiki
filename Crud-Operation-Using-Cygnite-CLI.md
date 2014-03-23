### Introduction

Generating crud may be painful using other framework, though there may be samples but still you need to write bunch of code to perform crud operations. Cygnite CLI makes it amusing. Cygnite CLI built on proven Symfony console component.

### Change to application directory

Open a terminal/command line window, and execute below command to change directory than run generate command to generate your sample crud application.

    cd /var/www/cygnite/console/bin

### Run Generate Command 

    php cygnite generate:crud controller_name database_name table_name

You can even make the command short and simple to perform same operation with your default database connection. 

    php cygnite generate:crud controller_name table_name

You can remove database name from the command as above, by doing that cygnite will identify default database connection from your configuration file **apps/configs/database.php** to generate crud.
Above single line of command make you available sample crud operation against your table.

### Sample Application 

Let us create a sample application using generate command. Let us generate Records controller, Categories model and appropiate views. 

     php cygnite generate:crud records categories

Controller, Model, Views, Fields Validation and Pagination etc all these nice features requires you to write simple generate command.

> Remember your **controller name** and **table name** should be underscore prefix.

### Run Application From Browser

Let's us enjoy our application simply browsing URL-

     http://localhost/cygnite/records

[Crud operation using Cygnite CLI](https://lh3.googleusercontent.com/-tX-wEOxd7KU/Uy6oR6-0mtI/AAAAAAAAAb8/FxdnlI8Xi0I/w1013-h445-no/cygnite-sample-crud_operation.png)

> You don't have to include index.php in url, because Cygnite skeleton application already shipped with .htaccess.