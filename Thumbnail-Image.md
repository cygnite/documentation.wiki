### ****Resize image using thumbnail component.****

Generating thumbnail image is very simple using cygnite framework component which is bundled with framework.
For Example :

 
    use Apps\Components\Thumbnail\Image;
 
    $thumb = new Image();
    //Your image location anywhere inside the framework  root directory
    $thumb->directory = 'Your image location';
    $thumb->fixedWidth  = 100;
    $thumb->fixedHeight = 100;
    $thumb->thumbPath = 'webroot/';
    $thumb->thumbName = '';
    $thumb->resize();