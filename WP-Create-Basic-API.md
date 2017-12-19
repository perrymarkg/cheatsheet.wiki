Install [Application Passwords](https://wordpress.org/plugins/application-passwords/)

```php
<?php

class WP_API_Snippet_Main {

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
        
    public function init_api(){
        // http://www.domain.com/wp-json/wp-api-snippet/posts/?id
        register_rest_route( 'wp-api-snippet', '/posts/(?P<id>\d+)', array(
            'methods' => 'GET', // GET, POST, PUT, PATCH, DELETE
            'callback' => array( $this, 'get_post'),
            'args' => array(
                'id' => array(
                    'validate_callback' => function($param, $request, $key) {
                        return is_numeric( $param );
                    }
                ),
            ),
            'permission_callback' => function () {
                return current_user_can( 'edit_others_posts' ); // Install user-role-editor plugin to enable custom roles.
            })
        );
    }

    public function get_post( $request ){
        // do whatever the hell you want with the request
        
        //  sample param requests below
        // $param = $request['some_param'];
        
        // Or via the helper method:
        // $param = $request->get_param( 'some_param' );
        
        // You can get the combined, merged set of parameters:
        // $parameters = $request->get_params();
        
        // The individual sets of parameters are also available, if needed:
        // $parameters = $request->get_url_params();
        // $parameters = $request->get_query_params();
        // $parameters = $request->get_body_params();
        // $parameters = $request->get_json_params();
        // $parameters = $request->get_default_params();
        
        // Uploads aren't merged in, but can be accessed separately:
        // $parameters = $request->get_file_params();
        $params = $request['id'];
        return $params;
    }

    public function del(){
        //wp_die('called');
    }

}
```

### Instantiate

```php
WP_API_Snippet_Main::get_instance();
```