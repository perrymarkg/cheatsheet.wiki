# Snippets for Woo Product
### Input fields
Render different input fields for woocommerce
```php
<?php

// Textfield
woocommerce_wp_text_input( 
	array( 
		'id'          => '_text_field', 
		'label'       => __( 'My Text Field', 'woocommerce' ), 
		'placeholder' => 'http://',
		'desc_tip'    => 'true',
		'description' => __( 'Enter the custom value here.', 'woocommerce' ) 
	)
);

// Textfield - number
woocommerce_wp_text_input( 
	array( 
		'id'                => '_number_field', 
		'label'             => __( 'My Number Field', 'woocommerce' ), 
		'placeholder'       => '', 
		'description'       => __( 'Enter the custom value here.', 'woocommerce' ),
		'type'              => 'number', 
		'custom_attributes' => array(
				'step' 	=> 'any',
				'min'	=> '0'
			) 
	)
);

// Textarea
woocommerce_wp_textarea_input( 
	array( 
		'id'          => '_textarea', 
		'label'       => __( 'My Textarea', 'woocommerce' ), 
		'placeholder' => '', 
		'description' => __( 'Enter the custom value here.', 'woocommerce' ) 
	)
);

// Select
woocommerce_wp_select( 
array( 
	'id'      => '_select', 
	'label'   => __( 'My Select Field', 'woocommerce' ), 
	'options' => array(
		'one'   => __( 'Option 1', 'woocommerce' ),
		'two'   => __( 'Option 2', 'woocommerce' ),
		'three' => __( 'Option 3', 'woocommerce' )
		)
	)
);

// Checkbox
woocommerce_wp_checkbox( 
array( 
	'id'            => '_checkbox', 
	'wrapper_class' => 'show_if_simple', 
	'label'         => __('My Checkbox Field', 'woocommerce' ), 
	'description'   => __( 'Check me!', 'woocommerce' ) 
	)
);

// Hidden field
woocommerce_wp_hidden_input(
array( 
	'id'    => '_hidden_field', 
	'value' => 'hidden_value'
	)
);
```
***
### Additional Product Data
Add custom fields to different tabs in admin add/edit product page

```php
<?php

class Additional_Product_Data{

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
        // General tab
        // see woocommerce/includes/admin/meta-boxes/views/html-product-data-general.php
        add_action('woocommerce_product_options_general_product_data', array($this, 'general_tab_data') );
        
        // Inventory tab
        // see woocommerce/inclues/admin/meta-boxes/views/html-product-data-inventory.php
        add_action('woocommerce_product_options_inventory_product_data', array($this, 'inventory_tab_data') );
        // Shipping tab
        // see woocommerce/inclues/admin/meta-boxes/views/html-product-data-shipping.php
        add_action('woocommerce_product_options_shipping', array($this, 'shipping_tab_data') );
        // Linked products tab
        // see woocommerce/inclues/admin/meta-boxes/views/html-product-data-linked-products.php
        add_action('woocommerce_product_options_related', array($this, 'linked_products_tab_data') );
        // Product variations tab
        // see woocommerce/includes/admin/meta-boxes/views/htm-variation-admin.php
        add_action('woocommerce_product_after_variable_attributes', array($this, 'variation_tab_data'), 10, 3);
        // save newly added attributes
        add_action('woocommerce_process_product_meta', array($this, 'save_custom_data') );
       
        // save product variation
        add_action('woocommerce_save_product_variation', array($this, 'save_product_variation'), 10, 2);
        // Display product variation on front-end
        add_filter('woocommerce_available_variation', array($this, 'display_variation_custom_fields'));
    }

    /* 
    *   Display data on general tab
    */

    function general_tab_data(){
        global $post;
        woocommerce_wp_text_input( 
            array( 
                'id'          => 'general_tab_data', 
                'label'       => __( 'Text Field', 'woocommerce' ), 
                'placeholder' => '',
                'desc_tip'    => 'true',
                'description' => __( 'Enter the custom value here.', 'woocommerce' ),
                'value'       => get_post_meta($post->ID, 'general_tab_data', true)
            )
        );
    }

    /* 
    * Display data on shipping tab
    */
    function inventory_tab_data(){
        global $post;
        woocommerce_wp_textarea_input( 
            array( 
                'id'          => 'inventory_tab_data', 
                'label'       => __( 'Textarea Field', 'woocommerce' ), 
                'placeholder' => '', 
                'description' => __( 'Enter the custom value here.', 'woocommerce' ),
                'value'       => get_post_meta($post->ID, 'inventory_tab_data', true)
            )
        );
    }

    /* 
    * Display data on shipping tab
     */
    function shipping_tab_data(){
        global $post;
        woocommerce_wp_select( 
            array( 
                'id'      => 'shipping_tab_data', 
                'label'   => __( 'My Select Field', 'woocommerce' ), 
                'options' => array(
                    ''      => __('Select value', 'woocommerce'),
                    'one'   => __( 'Option 1', 'woocommerce' ),
                    'two'   => __( 'Option 2', 'woocommerce' ),
                    'three' => __( 'Option 3', 'woocommerce' )
                ),
                'value' => get_post_meta($post->ID, 'shipping_tab_data', true)
            )
        );
    }

    /*
    * Display data on linked products tab
    */
    function linked_products_tab_data(){
        global $post;
        woocommerce_wp_checkbox( 
            array( 
                'id'            => 'linked_products_tab_data', 
                'label'         => __('My Checkbox Field', 'woocommerce' ), 
                'description'   => __( 'Check me!', 'woocommerce' ),
                'value'         => get_post_meta($post->ID, 'linked_products_tab_data', true)
                )
            );
    }

    /* 
    * Display data on variations tab
    */
    function variation_tab_data( $loop, $variation_data, $variation ){
        echo '<div>';
        woocommerce_wp_text_input( 
            array( 
                'id'          => "variation_tab_data[$loop]", 
                'label'       => __( 'Text Field', 'woocommerce' ), 
                'placeholder' => '',
                'desc_tip'    => 'true',
                'description' => __( 'Enter the custom value here.', 'woocommerce' ),
                'value'       => get_post_meta($variation->ID, 'variation_tab_data', true)
            )
        );
        echo '</div>';
    }

    function save_custom_data( $post_id ){
        // Save General
        $gtd = $_POST['general_tab_data'];
        if( !empty($gtd) )
            update_post_meta($post_id, 'general_tab_data', esc_attr($gtd) );
        // Save Inventory
        $inv = $_POST['inventory_tab_data'];
        if( !empty($inv) )
            update_post_meta($post_id, 'inventory_tab_data', esc_attr($inv) );
        // Save Shipping
        $ship = $_POST['shipping_tab_data'];
        if( !empty($ship) )
            update_post_meta($post_id, 'shipping_tab_data', esc_attr($ship) );
        // Save Linked Products
        $lp = $_POST['linked_products_tab_data'];
        if( !empty($lp) )
            update_post_meta($post_id, 'linked_products_tab_data', esc_attr($lp));
    }

    function save_product_variation( $variation_id, $loop ){
        $variation_data= $_POST['variation_tab_data'][$loop];        
        
        if( !empty($variation_data) )
            update_post_meta($variation_id, 'variation_tab_data', esc_attr($variation_data) );
    }
    
    function display_variation_custom_fields( $variations ){
        
        $variations['variation_data'] = get_post_meta($variations['variation_id'], 'variation_tab_data', true);
        return $variations;
        /* 
        * Copy woocommerce/templates/single-product/add-to-cart/variation.php then add the new variation
        *   <div class="woocommerce-variation-custom-textarea">
        *       {{{ data.variation.variation_data}}}
        *   </div>
        */
        
    }
}
```
***
### Product Attributes
Add additional input fields for product attributes in admin add/edit product page

```php
<?php

class Product_Attributes {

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
        add_action('woocommerce_after_add_attribute_fields', array($this, 'add_attribute_fields') );
        add_action('woocommerce_after_edit_attribute_fields', array($this, 'edit_attribute_fields') );
    }

    function add_attribute_fields(){
        echo '<div class="form-field">
            <label for="prod_attribute_field">'.__('New Product Attribute Field', 'woocommerce').'</label>
            <input type="text" name="prod_attribute_field" value="" id="prod_attribute_field" />
        </div>';       
    }

    function edit_attribute_fields(){
        echo '
        <tr class="form-field form-required">
            <th scope="row" valign="top">
                <label for="attribute_orderby">'.__( 'New Product Attribute Field', 'woocommerce' ).'</label>
            </th>
            <td>
                <input type="text" name="prod_attribute_field" value="" id="prod_attribute_field" />
            </td>
        </tr>';
    }

}
```
see `woocommerce/includes/admin/class-wc-admin-attributes.php` for more info
**NO HOOK FOR** adding additional attributes. Need to create new table to handle saving.
***


### Product Tab
Add new product tab for additional product details on product page in admin

```php
<?php

class Product_Tabs{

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
        add_filter('woocommerce_product_data_tabs', array($this, 'new_product_tabs') );
        add_action('woocommerce_product_data_panels', array($this, 'new_custom_tab_content'));
        add_action('woocommerce_process_product_meta', array($this, 'save_custom_tab_content') );
        
    }

    function new_product_tabs( $tabs ){
        
        $tabs['test_tab'] = array(
            'label'    => __( 'New Custom Tab', 'woocommerce' ),
            'target'   => 'new_custom_tab_class',
            'class'    => array( '' ),
            'priority' => 100,
        );
        return $tabs;
    }

    function new_custom_tab_content(){
        global $post;
        
        // ID should be the same as the 'target' of the parent tab.
        echo '<div id="new_custom_tab_class" class="panel woocommerce_options_panel">';
            // Text Field
        woocommerce_wp_text_input( 
            array( 
                'id'          => '_text_field', 
                'label'       => __( 'Sample Text Field', 'woocommerce' ), 
                'placeholder' => 'Placeholder',
                'desc_tip'    => 'true',
                'description' => __( 'Enter the custom value here.', 'woocommerce' ),
                'value' => get_post_meta($post->ID, '_text_field', true)
            )
        );
        echo '</div>';
    }

    function save_custom_tab_content( $post_id ){
        $text_field = wc_clean( $_POST['_text_field']);
        if( !empty($text_field) )
            update_post_meta($post_id, '_text_field', esc_attr($text_field) );
    }

}
```

see `woocommerce/includes/admin/meta-boxes/class-wc-meta-box-product-data.php` for more info

***

### Settings Page
Create  settings page tab

```php
<?php

class Settings_Page {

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
        
        add_filter( 'woocommerce_settings_tabs_array',  array($this, 'add_new_settings_tab'), 50 );
        
        // hook woocommerce_settings_tabs_{$new_tab_key}
        add_action( 'woocommerce_settings_tabs_new_settings_tab', array($this, 'set_new_settings_tab_fields') );
        add_action( 'woocommerce_update_options_new_settings_tab', array($this, 'update_new_settings_tab_fields') );
        
    }

    function add_new_settings_tab( $tabs ){
        $tabs['new_settings_tab'] = __( 'New Settings Tab', 'woocommerce' );
        return $tabs;
    }

    function set_new_settings_tab_fields(){
        woocommerce_admin_fields( $this->get_new_settings_tab_fields() );
    }

    private function get_new_settings_tab_fields(){
        $settings = array(
            'section_title' => array(
                'name'     => __( 'Section Title', 'woocommerce' ),
                'type'     => 'title',
                'desc'     => '',
                'id'       => 'new_settings_stitle'
            ),
            'title' => array(
                'name' => __( 'Title', 'woocommerce' ),
                'type' => 'text',
                'desc' => __( 'Description', 'woocommerce' ),
                'id'   => 'new_settings_title'
            ),
            'description' => array(
                'name' => __( 'Description', 'woocommerce' ),
                'type' => 'textarea',
                'desc' => __( 'Desc', 'woocommerce' ),
                'id'   => 'new_settings_desc'
            ),
            'section_end' => array(
                 'type' => 'sectionend',
                 'id' => 'new_settings_end'
            )
        );
        return $settings;
    }

    function update_new_settings_tab_fields(){
        woocommerce_update_options( $this->get_new_settings_tab_fields() );
    }
    
}
```

***

### Taxonomy
Create simple taxonomy
```php
<?php

class Taxonomy_Custom_Fields {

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
        
        /* 
        *  Hook for adding new fields 
        *  {$taxonomy_name}_add_form_fields
        *  {$taxonomy_name}_edit_form_fields
        */
        add_action( 'product_cat_add_form_fields', array( $this, 'add_category_fields' ) );
        add_action( 'product_cat_edit_form_fields', array( $this, 'edit_category_fields' ), 10 );
        
        // Save/Update
		add_action( 'created_term', array( $this, 'save_category_fields' ), 10, 3 );
		add_action( 'edit_term', array( $this, 'save_category_fields' ), 10, 3 );
    }

    function add_category_fields(){
        echo '<div class="form-field">
            <label for="new_cat_field">'.__('New Category Field', 'woocommerce').'</label>
            <input type="text" name="new_cat_field" id="new_cat_field" />
        </div>';
    }

    function edit_category_fields( $term ){
        $new_cat_field = get_woocommerce_term_meta($term->term_id, 'new_cat_field', true);
       
        echo '
        <tr class="form-field">
            <th scope="row" valign="top"><label>'.__( 'New Category Field', 'woocommerce' ).'</label></th>
            <td>
                <input type="text" name="new_cat_field" id="new_cat_field" value="'.$new_cat_field.'" />
            </td>
        </tr>';
    }

    function save_category_fields( $term_id, $tt_id = '', $taxonomy = '' ){
        if ( isset( $_POST['new_cat_field'] ) && 'product_cat' === $taxonomy ) {
			update_woocommerce_term_meta( $term_id, 'new_cat_field',  $_POST['new_cat_field'] );
		}
    }

}
```