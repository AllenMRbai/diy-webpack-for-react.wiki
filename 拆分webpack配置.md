项目开发时，我们常常需要用`webpack-dev-server`启动开发服务器，这样修改文件后，页面会自动刷新，很方便。

开发过程中，我们希望webpack的配置能尽量轻量，能快速响应我们的代码修改；发布上线时，我们希望webpack能对代码进行更多的处理来优化项目。所以开发的配置与生产上线的配置是有冲突的，因此我们需要将配置拆分开来。

我们将原来的`webpack.config.js`拆分为`webpack.common.js` `webpack.dev.js` `webpack.prod.js`。

## 注：

以下代码在v2.0.0内

## `webpack.common.js`

从命名就可以看出，这里是`production` `development`共用的配置。

```javascript
const path = require("path");

module.exports = {
  entry: "./src/index.jsx",
  resolve: {
    extensions: [".js", ".json", ".jsx"]
  },
  module: {
    rules: [
      {
        test: /\.jsx?$/,
        // include告诉webpack只对src下的js、jsx文件进行babel编译处理
        include: path.resolve(__dirname, "src"),
        use: "babel-loader"
      }
    ]
  }
};
```

## `webpack.dev.js`

我们使用`webpack-merge`将`webpack.common.js`合并进来。

需要下载的依赖

- webpack-merge

```javascript
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const merge = require("webpack-merge");
const common = require("./webpack.common");

module.exports = merge(common, {
  // 模式改为"development"
  mode: "development",
  // inline-source-map 给开发debugger带来方便
  devtool: "inline-source-map",
  output: {
    filename: "main.js",
    chunkFilename: "[name].chunk.js",
    path: path.resolve(__dirname, "dist"),
    publicPath: "/"
  },
  devServer: {
    // 该配置使webpack-dev-serve能支持spa(单页应用)，
    // 让未能命中的路径统统返回单页应用的入口html文件
    historyApiFallback: true
  },
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"]
      },
      {
        test: /\.(png|jpg|jpeg|svg|gif)$/,
        use: "file-loader"
      }
    ]
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/template.html",
      favicon: "./src/assets/favicon-32x32-next.png"
    })
  ]
});
```

## `webpack.prod.js`

同样的，我们使用`webpack-merge`将`webpack.common.js`的配置合并进来。

由于该配置用于打包发布上线，我们需要进行以下优化。

- 将css抽到单独的css文件
- 缓存处理
- 抽出三方库和webpack的runtime
- js、css、html代码的压缩
- 使用`source-map`替代`inline-source-map`
- code spliting与懒加载

### 将css抽到单独的css文件

前面我们用`css-loader`将`import`进来的css转为js模块。`style-loader`会生成一段代码，在运行时将css注入到html头部的`style`标签内。这样缺点是css代码被打包到了入口js文件内，不利于做缓存。而且网页打开的瞬间会有一小段时间没有css的样式，直到js运行将css注入到`style`标签内。优点是webpack打包比较快，所以`style-loader`适合用在开发。

在生产环境下，我们需要将css单独抽离到css文件内。我们需要用到`mini-css-extract`插件和它自带的loader来替代`style-loader`。

### 缓存处理

缓存是性能优化的重点，但有时候也会带来很多麻烦。如果我们的文件改变时，文件名也跟着变化，这样就可以避免浏览器的缓存；而且新生产的资源不会覆盖掉老资源，还能保证老资源的可访问性。

我们将`output`的`filename`配置为`[name].[contenthash].js`。`[contenthash]`是根据文件内容生成的一段hash值，文件内容发生变化，文件名就会跟着变化。但是这样还不够，因为我们所有的js，包括自己写的业务代码、第三方库还有webpack的runtime代码都打包到了一js文件中。我们每次修改业务内容后，用户都要将这些代码重新下载一遍。而第三方库不会经常被改变，runtime变化的频率也不会太高，所以我们应该将它们抽离出来，做长缓存。

### 抽出三方库和webpack的runtime

```javascript
// ...
optimization: {
    runtimeChunk: "single",
    splitChunks: {
      chunks: "all",
      maxInitialRequests: Infinity,
      minSize: 80 * 1024,
      minChunks: 1,
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: function(module, chunks, chacheGroupKey) {
            const packageName = module.context.match(
              /[\\/]node_modules[\\/](.*?)([\\/]|$)/
            )[1];
            return `vendor_${packageName.replace("@", "")}`;
          }
        }
      }
    }
  }
// ...
```
### js、css、html代码的压缩

压缩文件可以将注释、空格、换行去掉，大大减少文件的体积。webpack4在`development` mode下默认使用`terser-webpack-plugin`对js进行压缩。我们还需要对css、html进行压缩，因此我们需要重写optimization.minimizer来覆盖默认配置。

```javascript
// ...
optimization: {
    minimizer: [
      new OptimizeCssAssetsWebpackPlugin(),
      new TerserWebpackPlugin({ sourceMap: true }),
      new HtmlWebpackPlugin({
        template: "./src/template.html",
        favicon: "./src/assets/favicon-32x32-next.png",
        minify: {
          collapseWhitespace: true,
          removeComments: true,
          removeAttributeQuotes: true
        }
      })
    ]
  }
// ...
```

### 使用`source-map`替代`inline-source-map`

文件被压缩后会变得难以debugger,因此我们需要source map。

`inline-source-map`会将source map打包到js文件内，这样会增加文件的体积,仅适用在开发环境。使用`source-map`可以将source map单独打包到`.map`文件。用户打开页面时不会下载`.map`文件，除非他打开控制台调试。

```javascript
// ...
devtool: "source-map"
// ...
```

### code spliting与懒加载（lazy loading）

webpack官方文档内提到code spliting有三种方法,分别是

- 配置多入口
- 配置`optimization.splitChunks`
- 动态import

不过一般大家说的code spliting是利用动态import实现的资源懒加载（lazy loading），可以理解为按需加载。配置多入口和配置`optimization.splitChunks`一般用来将第三方代码抽离出来，一般被称为bundle spliting。

webpack官网内的例子：

```javascript
// src/print.js

console.log('The print.js module has loaded! See the network tab in dev tools...');
export default () => {
  console.log('Button Clicked: Here\'s "some text"!');
};
```

```javascript
// src/index.js

// ...
button.onclick = e => import(/* webpackChunkName: "print" */ './print').then(module => {
  var print = module.default;
  print();
});
// ...
```

这里的`print`模块只在用户点击按钮后才会加载。

单页应用内的很多页面和模块并不需要在用户访问首屏的时候就加载，它们很有可能在用户的访问过程中就根本不会被用到。所以在代码中使用懒加载是非常有必要的，它可以大大减少用户初次访问应用时的资源下载体积。

### 配置

```javascript
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const merge = require("webpack-merge");
const common = require("./webpack.common");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const CleanWebpackPlugin = require("clean-webpack-plugin");
const TerserWebpackPlugin = require("terser-webpack-plugin");
const OptimizeCssAssetsWebpackPlugin = require("optimize-css-assets-webpack-plugin");
const webpack = require("webpack");

module.exports = merge(common, {
  mode: "production",
  devtool: "source-map",
  output: {
    filename: "[name].[contentHash].js",
    chunkFilename: "[name].[contentHash].chunk.js",
    path: path.resolve(__dirname, "dist"),
    publicPath: "/"
  },
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [MiniCssExtractPlugin.loader, "css-loader"]
      },
      {
        test: /\.(png|jpg|jpeg|svg|gif)$/,
        use: {
          loader: "url-loader",
          options: {
            limit: 1024 * 8,
            name: "img/[name].[hash:8].[ext]"
          }
        }
      }
    ]
  },
  optimization: {
    runtimeChunk: "single",
    minimizer: [
      new OptimizeCssAssetsWebpackPlugin(),
      new TerserWebpackPlugin({ sourceMap: true }),
      new HtmlWebpackPlugin({
        template: "./src/template.html",
        favicon: "./src/assets/favicon-32x32-next.png",
        minify: {
          collapseWhitespace: true,
          removeComments: true,
          removeAttributeQuotes: true
        }
      })
    ],
    splitChunks: {
      chunks: "all",
      maxInitialRequests: Infinity,
      minSize: 80 * 1024,
      minChunks: 1,
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: function(module, chunks, chacheGroupKey) {
            const packageName = module.context.match(
              /[\\/]node_modules[\\/](.*?)([\\/]|$)/
            )[1];
            return `vendor_${packageName.replace("@", "")}`;
          }
        }
      }
    }
  },
  plugins: [
    new CleanWebpackPlugin(),
    new MiniCssExtractPlugin({
      filename: "[name].[contentHash].css",
      chunkFilename: "[id].[contentHash].css"
    }),
    new webpack.HashedModuleIdsPlugin()
  ]
});
```
