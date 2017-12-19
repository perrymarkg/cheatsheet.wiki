`dataProvider` is "always" a required field for uiComponents.
defined within `dataSource` node as an argument.

`dataProvider` class should extend \Magento\Ui\DataProvider\AbstractDataProvider

the class should implement the `getData()` method.
this will provide the data to the ui.

`dataProvider` class should be different for grid and form uiComponents.

For form uiComponent implementation
see  `Magento\Cms\Model\Block\DataProvider.php`

For listing uiComponent implementation
see `Magento\Cms\etc\di.xml`
the dataSource name and class is injected in `Magento\Framework\View\Element\UiComponent\DataProvider\CollectionFactory`
the class for this should extend the Collection model and implements the searchResultsIterface
see `Magento\Cms\Model\ResourceModel\Block\Grid`