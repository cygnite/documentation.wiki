### **Configuration**

We believe in painless developement. Generating pagination is very simple with Cygnite Framework. Very few configuration, almost zero configuration. Cygnite Pagination is completely model based. 

### **Pagination with Model**

You just have to set how many records should display per page in your model. And there are two way you can set current page number -

1. Set page number using model. or 
2. Set page number using fetchAll() method.

1.  Let us consider model is ShoppingProducts.

        namespace Apps\Models;

        use Cygnite\Helpers\Url;
        use Cygnite\Database\ActiveRecord;

        class ShoppingProducts extends ActiveRecord
        {
           //your database connection name
           protected $database = 'cygnite';

           protected $primaryKey = 'id';

           public $perPage = 5; // Set Pagination per page

           public function __construct()
           {
               parent::__construct();
           }
         
           // Set Current Page Number using URL segment
           protected function pageNumber()
           {
               return Url::segment(3);
           }
        }

2. If you don't wish to set current page number using model you can use Finder method to set current page number to pagination.

        $products = ShoppingProducts::fetchAll(
               array(
                   'orderBy' => 'id desc',
                   'paginate' => array(
                       'pageNumber' => Url::segment(3)
                    )
               )
         );

That's all you are done. 

### **Create Pagination Links**

     $links = ShoppingProducts::createLinks();

     <div class="content">
           .......          
     </div> 
     <div id="pagination"> <?php echo $links; ?></div>


Your pagination links will genearte with createLinks(), hold links into variable and render it where you would like to display pagination.