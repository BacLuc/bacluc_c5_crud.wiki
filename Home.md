# How to use basic_table_package
1. Download Zip and unzip or clone into your conrete5 packages folder this project.
2. In your concrete5 Website, go to Extend Concrete5, the BasicTablePackage is Listed. klick Install.
3. Download Zip and unzip [https://github.com/BacLuc/bacluc_event_package](https://github.com/BacLuc/bacluc_event_package) into your conrete5 packages folder.
4. Change the folder name to [yourPackageHandle]
5. Open [yourPackageHandle]/controller.php, change the following code:

 ```PHP
namespace Concrete\Package\BaclucEventPackage;
```
To Your Namespace, first letter Camelcase, then remove every _ and replace the letter after with it's uppercase letter.

 ```PHP
 protected $pkgHandle = 'bacluc_event_package';
```
to [yourPackageHandle]


 ```PHP
  protected $pkgAutoloaderRegistries = array(
      //  'src/FieldTypes/Statistics' => '\BasicTablePackage\FieldTypes'
           'src'                      => 'Concrete\Package\BaclucEventPackage\Src'
    );
```


