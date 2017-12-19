Create React JS without using create-react-app

Run the ff:
```cli
npm init

npm install --save react react-dom

npm install --save webpack webpack-dev-server

npm install --save-dev babel-cli babel-core babel-loader babel-plugin-transform-object-rest-spread babel-preset-es2015 babel-preset-react babel-preset-stage-0 babel-register
```

Add to package.json

```
"babel": {
    "presets": [
      "es2015",
      "react",
      "stage-0"
    ],
    "plugins": [
      "transform-object-rest-spread"
    ]
},
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "./node_modules/.bin/webpack-dev-server --config ./webpack/webpack.dev.config.js"
  }
```
Then run:
```
mkdir webpack

cd webpack

touch webpack.dev.config.js
```
Next add to webpack.dev.config.js
```
var webpack = require('webpack');
var path = require('path');

var parentDir = path.join(__dirname, '../');

module.exports = {
    entry: [
        path.join(parentDir, 'index.js')
    ],
    module: {
        loaders: [{
            test: /\.(js|jsx)$/,
                exclude: /node_modules/,
                loader: 'babel-loader'
            },{
                test: /\.less$/,
                loaders: ["style-loader", "css-loder", "less-loader"]
            }
        ]
    },
    output: {
        path: parentDir + '/dist',
        filename: 'bundle.js'
    },
    devServer: {
        contentBase: parentDir,
        historyApiFallback: true
    }
}

```
Then run:

```
npm install --save-dev style-loader css-loader less-loader

npm install --save-dev less
```
Create `index.html` in root directory

```html
<!DOCTYPE html>
<html>
    <head>
        <title> Ideal React Seed </title>
    </head>
    <body>
        <div id="app"></div>
        <script type="text/javascript" src="/bundle.js"></script>
    </body>
</html>
```
Create `index.js`

```javascript
import React from 'react';
import ReactDOM from 'react-dom';

// main app
import App from './App';

ReactDOM.render(<App />, document.getElementById('app'))
```

Create `app.js`

```javascript
import React, {Component} from 'react';

export default class App extends Component {
    render () {
        return <p>This is my new react app</p>
    }
}
```