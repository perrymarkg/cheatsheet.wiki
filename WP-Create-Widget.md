Basic Widget Plugin Structure

```php
<?php

class WP_Widgets_Demo {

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
        add_action('widgets_init', array($this, 'register_widgets'));
    }

    function register_widgets(){
        register_widget( 'Widget_Demo' );
    }

}

class Widget_Demo extends WP_Widget {

    function __construct(){
        
        parent::__construct(
            'widget_demo', // widget ID
            'Sample Widget Demo', // widget Name to display
            array('description' => 'Widge Description') // Options
        );
    }

    function widget( $args, $instance ){
        $title = $instance['title'];
        $content = $instance['content'];
        /**
         * Define $args before_* and after_* for theme
         */
        echo $args['before_widget'];
        if( !empty($title) )
            echo $args['before_title'] . $title . $args['after_title'];
        
        echo '<div>'.$content.'</div>';
        echo $args['after_widget'];
    }

    /**
     * The form that will be displayed by this widget
     *
     *  $instance[{attribute}] will contain the values for the widget make sure to match the $instance with the ::update() function
     * 
     * @param [type] $instance
     * @return void
     */
    function form( $instance ){
        $title = isset($instance['title']) ? $instance['title'] : 'Default Title';
        $content = isset($instance['content']) ? $instance['content'] : '';
        echo '<p><label for="'.$this->get_field_id('title').'">Title</label></p>';
        echo '<p><input type="text" class="widefat" name="'.$this->get_field_name('title').'" id="'.$this->get_field_id('title').'" value="'.esc_attr($title).'" /></p>';
        
        echo '<p><label for="'.$this->get_field_id('content').'">Content</label></p>';
        echo '<p><textarea name="'.$this->get_field_name('content').'" id="'.$this->get_field_id('content').'">'.esc_attr($content).'</textarea></p>';
    }

    function update( $new_instance, $old_instance ){
        $instance = array();
        $instance['title'] = !empty( $new_instance['title']) ? strip_tags( $new_instance['title'] ) : '';
        $instance['content'] = !empty( $new_instance['content']) ? strip_tags( $new_instance['content'] ) : '';
        return $instance;
    }

}
```

### Instantiate
```php
WP_Widgets_Demo::get_instance();
```