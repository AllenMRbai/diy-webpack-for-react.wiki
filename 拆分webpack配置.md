项目开发时，我们常常需要用`webpack-dev-server`启动开发服务器，这样修改文件后，页面会自动刷新，很方便。

开发过程中，我们希望webpack的配置能尽量轻量，能快速响应我们的代码修改；发布上线时，我们希望webpack能对代码进行更多的处理来优化项目。所以开发的配置与生产上线的配置是有冲突的，因此我们需要将配置拆分开来。

我们将原来的`webpack.config.js`拆分为`webpack.common.js` `webpack.dev.js` `webpack.prod.js`。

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
- 抽出三方代码库和webpack的runtime
- 使用`source-map`替代`inline-source-map`
- code spliting与懒加载
- js、css、html代码的压缩

### 将css抽到单独的css文件

前面我们用`css-loader`