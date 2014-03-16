### How to add script ?

You can add script to the page using assets helper. For example-

     use Cygnite\Helpers\Assets;
     echo Assets::addScript('assets/js/cygnite/jquery.js');

### How to add stylesheet ?

Add styles to the page using assets helper. For example-

     use Cygnite\Helpers\Assets;
     echo Assets::addStyle('assets/css/cygnite/style.css');

### How to add link ?

You can add link with its attributes to the page as below.

     use Cygnite\Helpers\Assets;
     echo Assets::addLink('user/list', 'users', array('title'=>'users details'));

### HTML Entities
     use Cygnite\Helpers\Html;
     echo Html::entities($your-string);

### HTML Entities Decode

     use Cygnite\Helpers\Html;
     echo Html::decode($your-string);

### HTML Special Characters

     use Cygnite\Helpers\Html;
     echo Html::specialCharacters($your-string);

### HTML Sanitize

     use Cygnite\Helpers\Html;
     echo Html::sanitize($your-string);