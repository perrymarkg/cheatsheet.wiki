### Installation on Windows

```
npm install laravel-mix cross-env --save-dev
cp -r node_modules/laravel-mix/setup/webpack.mix.js ./
```

In copied webpack.mix.js set files to be compiled **DO NOT FORGET the .setPublicPath** or else it will not run properly
```
let mix = require('laravel-mix');

mix.js('src/app.js', 'dist')
   .sass('src/app.scss', 'dist')
   .setPublicPath('dist');
```

### CI Integration using AXIOS, Bootstrap, Jquery, SocketIO

Install needed dependencies `popper.js`, `axios` etc.. then create the `bootstrap.js` file

```javascript
window._ = require('lodash');
window.Popper = require('popper.js').default;

window.base_url = document.head.querySelector('meta[name="base"]').content;
window.token = document.head.querySelector('meta[name="token"]').content;
if (!token) {
    console.error('Token not found');
} 

try {
    window.$ = window.jQuery = require('jquery');

    require('bootstrap');
} catch (e) {}

window.axios = require('axios');
window.axios.defaults.baseURL = base_url;
window.axios.defaults.headers.post['Content-Type'] = 'application/x-www-form-urlencoded';
window.axios.defaults.headers.common['X-Requested-With'] = 'XMLHttpRequest';

window.io = require('socket.io-client');
window.socket = io.connect('http://localhost:3000');
```

Include this file by simply using `require('./bootstrap.js');`


### How to AXIOS on CI with CSRF

```javascript
        // default data is being sent as JSON object by default so use URLSearchParams instead
        const params = new URLSearchParams();
        params.append('color', color);
        params.append('token', token);
        axios.post(
            'testvue/savesettings', params
        )
        .then(function(r){
            socket.emit('settings saved', {color: r.data.color})
        })
        .catch(function(e){
            console.log(e);
        })
```

#### CI + AXIOS AJAX File Upload

```html+php
<?php echo form_open_multipart('', array('id' => 'settings_form')); ?>
...
<input type="file" id="myFile" name="userfile" size="20" />
...
<?php echo form_close(); ?>
```

```javascript
const data = new FormData();
data.append('color', color);
data.append('token', token);
data.append('file', $('#myFile')[0].files[0])

axios.post(
    'testvue/savesettings', data
)
.then(function(r){
    socket.emit('settings saved', {color: r.data.color})
})
.catch(function(e){
    console.log(e);
})
```

```php
$config['upload_path']          = './uploads/';
        $config['allowed_types']        = 'gif|jpg|png|txt';
        $config['max_size']             = 2048;
        $config['max_width']            = 1024;
        $config['max_height']           = 768;

        $this->load->library('upload', $config);
        
        if ( ! $this->upload->do_upload('file'))
        {
                $error = array('error' => $this->upload->display_errors());

               var_dump($error);
        }
        else
        {
                $data = array('upload_data' => $this->upload->data());

                $this->load->view('upload_success', $data);
        }

```
