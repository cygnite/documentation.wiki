Cygnite Framework allows you to cache your page with three popular way-

* File Cache
* APC Cache
* Memcache

### **Configurations**

You can configure cache in **apps/configs/application.php** to use cygnite file cache system.

* i.   Enable cache in your config file by TRUE/ FALSE
* ii.  Give your cache name which name cache should generate. Default value is cf_cache.
* iii. You can also change your cache file extensions by config.
* iv.  Provide cache type to **file** to cache using dummy file cache.
* v.   Your cache files are stored into your apps/temp/cache/ folder. You can optionality change your path in config.

### **How to cache your page ?**

Caching view page is very simple.

For example-

     use Cygnite\Libraries\Cache\Storage\FileCache;

     FileCache::instance()->save('welcomepage', $this->render("welcome",TRUE));

The render method will return your view page as string which used to store in cache.

### **How to retrieve your cached page ?**

Your cached page are stored into the file as json format which can be retrieve via your cache key. You can pass third parameter expire time to destroy your cached page.

     use Cygnite\Libraries\Cache\Storage\FileCache;

     echo FileCache::instance()->fetch('welcomepage');

### **APC Caching**

APC is one of the most popular caching technique. You should have APC configured in your system to use APC 
Caching.

### **Store data into APC**

Store your data or page into APC cache to boost your application performance. For example-

      use Cygnite\Libraries\Cache\Storage\Apc;

      Apc::instance()->store($key,$value);

### Set Lifetime of APC cache

You can set cache life time by -

      use Cygnite\Libraries\Cache\Storage\Apc;

      Apc::instance()->setLifeTime('Your time in sec');

If you don't set life time Cygnite will use default life time of apc cache as 600s.

### **Retrieve your data from APC**

Fetch data from APC -

     use Cygnite\Libraries\Cache\Storage\Apc;

     Apc::instance()->fetch('Your cache key');

### **Manually destroy your data from APC**

Destroy the data from APC by key-

     use Cygnite\Libraries\Cache\Storage\Apc;

     Apc::instance()->destroy('Your-cache-key');

### **Memcache**

You must have memcache configured in your system to use this library.

### Add Your Server

Call add server method to initialise the server. By default Cygnite connect with localhost and port number 11211.

    use Cygnite\Libraries\Cache\Storage\CMemCache;

    CMemCache::instance()->addServer($host,$port);

### **Store data into memcache**

Store your data into memcache by key-

    use Cygnite\Libraries\Cache\Storage\CMemCache;

    CMemCache::instance()->store($key,$value);

### **Fetch data from memcache**

    use Cygnite\Libraries\Cache\Storage\CMemCache;

    CMemCache::instance()->fetch($key);

### **Destroy your data from memcache**

    use Cygnite\Libraries\Cache\Storage\CMemCache;

    CMemCache::instance()->destroy($key);

That's all about the Cygnite Framework caching system. We are constantly upgrading core files to make it better.