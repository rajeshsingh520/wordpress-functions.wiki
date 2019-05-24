
## This will add the image ready to use for inline
```php
function attachInlineImage() {  
    global $phpmailer;  
    $file = WP_CONTENT_DIR . '/uploads/2019/03/hoodie-with-pocket-2.jpg'; //phpmailer will load this file  
    $uid = 'hoodie-with-pocket-2'; //will map it to this UID  
    $name = 'file.jpg'; //this will be the file name for the attachment  
    if (is_file($file)) {  
      $phpmailer->AddEmbeddedImage($file, $uid, $name);  
    }  
  }  
  
 add_action('phpmailer_init','attachInlineImage');
```

## Using the attached image in wp_mail message part 
```html
<img src="cid:hoodie-with-pocket-2">
```