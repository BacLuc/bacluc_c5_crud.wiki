# How to use basic_table_package
* Download Zip and unzip or clone into your conrete5 packages folder this project. (You need concrete 5.7.4 or higher for this block)
* In your concrete5 Website, go to Extend Concrete5, the BasicTablePackage is Listed. klick Install.
* Download Zip and unzip [https://github.com/BacLuc/bacluc_event_package](https://github.com/BacLuc/bacluc_event_package) into your conrete5 packages folder.
* Change the folder name to [yourPackageHandle]
* Open [yourPackageHandle]/controller.php, change the following code:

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
And Replace BacLucEventPackage with your Namespace Name.

Change the return value of getPackageName() and getPackageDescription()

 ```PHP
  //add blocktypeset
            if (!BlockTypeSet::getByHandle('bacluc_event_set')) {
                BlockTypeSet::add('bacluc_event_set', 'Appointment', $pkg);
            }

            BlockType::installBlockType("bacluc_event_block", $pkg);
```
if you want to organise your blocks in sets, add them here in the install() method. The Handle has to be unique.
Install your BlockTypes with BlockType::installBlockType("bacluc_event_block", $pkg);

in the uninstall method, uninstall your blocks with
```PHP
$block = BlockType::getByHandle("bacluc_event_block");
$blockId = $block->getBlockTypeID();
$db->query("DELETE FROM BlockTypes WHERE btID = ?", array($blockId));

```
in the try block before parent::uninstall()

* Rename the File [yourPackageHandle]/src/Event.php to the Name of your Entity. (Has to Start with Camelcase and has to have the same name as the class inside.

Change the Namespace of the File.

Change @Table(name="BaclucEvents") to your Table Name

Change the Name of the class

leave the id field as it is, and customize the Fields you want for your entity. @see [http://doctrine-orm.readthedocs.org/projects/doctrine-dbal/en/latest/reference/types.html](http://doctrine-orm.readthedocs.org/projects/doctrine-dbal/en/latest/reference/types.html) for available types and their mapping. Attention, if you use a type that is mapped to DateTime (other another PHP Class), and you want to save a value which is not of this type, you get an exception.

Leave the __construct() method as it is

```PHP
public function setDefaultFieldTypes(){
        parent::setDefaultFieldTypes();
        /**
         * because Entity::setDefaultFieldTypes does not detect special field types like Wysiwyg field or filefield, they have to be set here manually.
         * The only Fields Entity::setDefaultFieldTypes detects are date, DropdownLinkField (m:1 relation), DropdownMulitLInkField (n:m relation)
         */
        $this->fieldTypes['description']=new WysiwygField("description",t("Description"),"description");
        $this->fieldTypes['infofile']= new FileField("infofile", t('Info'), "info");
        $this->fieldTypes['registerfile']= new FileField("registerfile", t('Anmeldung'), "register");
    }

```
Set your special Field Types for PHP Handling of these Database Fields here.

Leave the getter and setter and magic methods as they are


```PHP
/**
     * Returns the function, which generates the String for LInk Fields to identify the instance. Has to be unique to prevent errors
     * @return \Closure
     */
    public static function getDefaultGetDisplayStringFunction(){
        $function = function(Event $item){
            $dateField = new DateField("test", "test", "test");

            $returnString =$item->title;
            $dateField->setSQLValue($item->date_from);
            $returnString.= " ".$dateField->getTableView();
            if($item->date_to != null){
                $returnString =$item->title;
                $dateField->setSQLValue($item->date_to);
                $returnString.= " ".$dateField->getTableView();
            }

            return $returnString;
        };
        return $function;
    }

```
Change this method so that it returns a unique string of your Object to identify for n:m Relations.

Attention, if you change the Fields of the Entity, you have to reinstall the block that the changes have an effect.


The src Folder is a little special. You noticed that the Folder is lowercase, but the namespace is camelcase. Concrete5 has so called modified psr4 namespace rule, but in this src Folder, it is the not modified psr4 namespace rule. But the src Folder itself has to be lowercase. Folders in the src Folder have to start with camelcase and no _, and they are mapped to namespaces which start with camelcase and no _. Classes inside these Folders have to be in a file with the same name and a camelcase first letter.

8. Rename blocks/bacluc_event_block to your Blockname. (yes, here, its again the modified psr4 namespace rule, and starting with camelcase letter will not work. And blocks is mapped to \Block.

9. Open and change the following lines of [yourpackagehandle]/blocks/[yourblockname]/controller.php

Change the namespace

change $btHandle

change $header

change $btDefaultSet

change the model in
```PHP
 $this->model = new Event();
 parent::__construct($obj);
```
to your Entity, don't forget the use Statement if you don't want to write the classname with namespace.


If you want to add Options, you can do it like this:
 
```PHP
 

 // add blockoptions here if you wish
        $this->requiredOptions = array(
            new TextBlockOption(),
            new DropdownBlockOption(),
            new CanEditOption()
        );

        $this->requiredOptions[0]->set('optionName', "Test");
        $this->requiredOptions[1]->set('optionName', "TestDropDown");
        $this->requiredOptions[1]->setPossibleValues(array(
            "test",
            "test2"
        ));

        $this->requiredOptions[2]->set('optionName', "testlink");

```

change getBlockTypeDescription() and getBlockTypeName()

* 2. In your concrete5 Website, go to Extend Concrete5, your Package is Listed. klick Install, and your Block is now available.



## Advanced Block Editing.
* If you want to add custom Javascript: edit auto.js, it will be automatically loaded. jQuery and Bootstrap is already loaded. just start with
```Javascript
(function($){

})(jQuery)

```
for css, it's the same with view.css

* If you want to add Libraries, add them to a js Folder in your block. It will be automatically loaded, but not when you add a block. to achieve that, you have to add the following lines to your [yourpackagehandle]/blocks/[yourblockname]/controller.php


```PHP
 
 /**
     * list needed javascript/css files
     */
    public function on_start()
    {
        $package = Package::getByHandle("basic_table_package");
        $al = \Concrete\Core\Asset\AssetList::getInstance();
        

        $al->register(
            'javascript', 'bootgrid', 'blocks/basic_table_block_packaged/js/jquery.bootgrid.min.js',
            array('minify' => false, 'combine' => true)
            , $package
        );

        
        $al->register(
            'css', 'bootgridcss', 'blocks/basic_table_block_packaged/css/jquery.bootgrid.min.css',
            array('minify' => false, 'combine' => true)
            , $package
        );

        $al->register(
            'css', 'basicTablecss', 'blocks/basic_table_block_packaged/view.css',
            array('minify' => false, 'combine' => true)
            , $package
        );

        $al->registerGroup('basictable', array(
            array('css', 'tagsinputcss'),
            array('css', 'datepickercss'),
            array('css', 'bootgridcss'),
            array('css', 'basicTablecss'),
            array('javascript', 'jquery'),
            array('javascript', 'bootstrap'),
            array('javascript', 'typeahead'),
            array('javascript', 'datepicker'),
            array('javascript', 'bootgrid'),
            array('javascript', 'tagsinput'),
        ));

    }

    /**
     * register needed javascript
     */
    public function registerViewAssets()
    {
        $this->requireAsset('basictable');
    }

    /**
     * register also for add form
     */
    public function add()
    {
        $this->requireAsset('basictable');
    }
```


* to change the icon, just save another icon.png in your package or block folder.


That's it, happy coding