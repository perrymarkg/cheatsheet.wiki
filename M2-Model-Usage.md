Model usage inside a controller

```php

<?php

// inject the model in the constructor as a factory
public function __construct(
            \Magento\Backend\App\Action\Context $context,
            \Magento\Framework\View\Result\PageFactory $resultPageFactory,
            \Prymag\BannerSlider\Model\SlidesFactory $slidesFactory // Model inject as a factory, this model is the one that extends \Magento\Framework\Model\AbstractModel
) {
      parent::__construct($context);
      $this->resultPageFactory = $resultPageFactory;
      $this->collectionFactory = $slidesFactory;
}

// sample model usage
public function execute(){
        
        // create the model
    $slides = $this->collectionFactory->create();
    
    // gets all data
    var_dump($slides->getCollection()->getData());
    
    // load data by id
    $item = $slides->load(1);
    var_dump($item->getData());
    return  $this->resultPageFactory->create();
}
```