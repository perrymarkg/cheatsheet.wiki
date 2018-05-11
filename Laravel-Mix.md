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