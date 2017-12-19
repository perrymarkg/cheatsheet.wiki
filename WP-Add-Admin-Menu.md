Menu Code

```php
<?php

class WP_Menu_Demo {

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
        add_action('admin_menu', array($this, 'sample_menu'));
        add_action('admin_init', array($this, 'register_sample_menu_settings'));
    }

    function sample_menu(){
        add_menu_page( 
            'Sample Menu', // Page Title
            'Top Level Sample ', // Menu Title
            'manage_options', // Capability
            'wp-code-snippets/sample-menu-page.php', // Slug 
            array($this, 'sample_menu_page'), // Callable function
            'dashicons-tickets', // icon
            6  // Menu position
        );
        
    }

    function sample_menu_page(){
        ob_start();
        include_once( plugin_dir_path(__FILE__) . '/templates/admin-menu-template.php' );
        $template = ob_get_contents();
        ob_end_clean();
        echo $template;
    }

    function register_sample_menu_settings(){
        register_setting( 'settings-slug-name', 'sample_text');
        register_setting( 'settings-slug-name', 'sample_text_area' );
        register_setting( 'settings-slug-name', 'sample_dropdown' );
    }

}
```
Instantiate Menu

```php
WP_Menu_Demo::get_instance();
```

***
### Then create menu template.

Create folder "_template_" inside current file directory and create "_admin-menu-template.php_" file

```html+php
<div class="wrap">
    <h1>Sample Menu</h1>
    <hr/>
    <?php settings_errors(); ?>

    <form method="post" action="options.php">
        <?php 
            settings_fields( 'settings-slug-name' );
            do_settings_sections( 'settings-slug-name' ); 
        ?>

        <label for="sample-text">Sample Text</label><br/>
        <input type="text" name="sample_text" id="sample_text" value="<?php echo esc_attr( get_option('sample_text') ); ?>">
        <br/><br/>
        <label for="sample_text_area">Sample Text Area</label><br/>
        <textarea name="sample_text_area" id="sample_text_area"><?php echo esc_attr( get_option('sample_text_area') );?></textarea>

        <br/><br/>
        <label for="sample_dropdown">Sample Dropdown</label><br/>
        <select name="sample_dropdown" id="sample_dropdown">
            <?php 
                $choices = array('default', 'one', 'two', 'three', 'four');
                $val = get_option('sample_dropdown');
                foreach($choices as $c){
                    $selected = $val == $c ? 'selected="selected"' : '';
                    echo '<option value='.$c.' '.$selected.'>'.strtoupper($c).'</option>';
                }
            ?>
        </select>
        <?php submit_button(); ?>
    </form>
</div>
```


