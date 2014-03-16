### **How to download files ?**

Download your file with downloader library. 

    use Cygnite\Libraries\Downloader;
    
    $download = new Download;
    $download->file('Your File Path');

This library allows you to download different kind of files.

Few extensions are - jpeg, jpg, gif,png, pdf, docx, zip, xls, video formats, etc.

> [NB: You can download the files which are available inside root directory. But you may have multiple sub directories inside.]