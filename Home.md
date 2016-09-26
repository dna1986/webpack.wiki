Welcome to the webpack wiki!
 var webpack = require("webpack");

module.exports = {
    entry: "./app/entry.js",
    output: {
        path: __dirname + "/dist",
        filename: "bundle.js"
    },
    module: {
        preLoaders: [
           {
             test: /\.js$/,
             exclude: [/node_modules/,/semantic/],
             loader: 'jshint-loader'
           }
        ],
        loaders: [
            {
              test: /\.css$/,
              loaders: ['style-loader', 'css-loader']
            },
            {
              // a regular expression that tests what kind of files to run through this loader.
              // As you can see, we have added a regex to test all files with an es6 extension.
              test: [/\.js$/, /\.es6$/],

              // which files the loader should exclude/ignore.
              //  We have added the node_modules folder
              exclude: /node_modules/,

              // the name of the loader we are going to use
              loader: 'babel-loader',

              // You can pass options to the loader by writing them as a query string
              //  or by using the query property as we have done above
              query: {
                presets: ['react', 'es2015']
              }
            },
            {
               test: /\.png$/,
               loader: "url-loader?limit=100000"
             },
             {
               test: /\.jpg$/,
               loader: "file-loader"
             },
             {
               test: /\.(woff|woff2)(\?v=\d+\.\d+\.\d+)?$/,
               loader: 'url?limit=10000&mimetype=application/font-woff'
             },
             {
               test: /\.ttf(\?v=\d+\.\d+\.\d+)?$/,
               loader: 'url?limit=10000&mimetype=application/octet-stream'
             },
             {
               test: /\.eot(\?v=\d+\.\d+\.\d+)?$/,
               loader: 'file-loader'
             },
             {
               test: /\.svg(\?v=\d+\.\d+\.\d+)?$/,
               loader: 'url?limit=10000&mimetype=image/svg+xml'
             }
        ]
    },
      plugins: [
          new webpack.ProvidePlugin({
              '$': 'jquery',
              'jQuery': 'jquery',
              'window.jQuery': 'jquery'
          })
      ],
    resolve: {
      extensions: ['', '.js', '.es6']
    }
};
