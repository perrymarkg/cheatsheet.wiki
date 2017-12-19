# Simple Pagination Snippet


Get pages and items
```php
    include_once('vendor/autoload.php');
    $db = new ezSQL_pdo('mysql:host=localhost;dbname=sql_demo', 'root', 'mysql');
    $total = $db->get_var("SELECT count(firstName) FROM employees");
    $per_page = 5;
    $pages = ceil( $total / $per_page );
    $current_page = isset($_GET['page']) ? $_GET['page'] : 1;
    $offset = $current_page == 0 ? 0 : $per_page * ($current_page - 1);
    
    $employees = $db->get_results("SELECT * FROM employees ORDER BY firstName ASC LIMIT {$offset}, {$per_page}");
```

Display buttons
```html+php
<ul class="pagination">
                <?php
                for( $i = 1; $i <= $pages; $i++ ) {
                    $current = isset($_GET['page']) && $_GET['page'] == $i ? 'active' : '';
                    echo sprintf('<li class="page-item %s"><a href="?page=%s" class="page-link">%s</a></li>', $current, $i, $i);
                }
                ?>
            </ul>
```

