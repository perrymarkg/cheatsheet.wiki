Update a div once a product has been added to cart.
```php
<?php
/*
* Class to handle cart fragments
*/ 
class Cart_Fragments {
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
        add_filter('woocommerce_add_to_cart_fragments', array($this, 'add_cart_fragments') );
    }
    function add_cart_fragments( $fragments ){
        // Do whatever the hell you want.
        // Follow $fragments['.target-class-name'] = 'value' or $fragments['#target-id-name'] = 'value'
        
        //$fragments['.woocommerce-mini-cart__buttons'] = 'Test';
        return $fragments;
    }
}
```