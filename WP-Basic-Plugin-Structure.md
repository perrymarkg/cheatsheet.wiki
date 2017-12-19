Basic Plugin structure for creating wordpress plugin

```php <?php
/*
Plugin Name: Plugin Name
Description: Plugin Description
Version: 0.1
Author: Perry
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
*/
class Basic_Plugin_Structure {
    protected static $instance;
    
    public static function init(){
        if (self::$instance == null) {
            self::$instance = new self();
        }
    }
    
    public static function get_instance(){
        if (self::$instance == null) {
            self::init();
        }
        return self::$instance;
    }
    function __construct(){
        register_activation_hook( __FILE__, array($this, 'plugin_activated') );
        register_deactivation_hook( __FILE__, array($this, 'plugin_deactivated') );
        
        
    }
    function plugin_activated(){
        // do Something when plugin is activated.
        // create tables, insert data, etc..
        // deactive if a plugin dependency does not exist
        
        /* 
        if( !is_plugin_active('plugin-name') )
            deactivate_plugins( plugin_basename( __FILE__ ) );
         */
    }
    function plugin_deactivated(){
        // do something when plugin is deactivated
    }
}

WP_Code_Snippets::get_instance();
```

***

