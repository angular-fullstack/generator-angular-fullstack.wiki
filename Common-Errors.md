[Webpack error when sass styling used](#webpack-sass-error)  

<a name="webpack-sass-error"/>

### Webpack error when sass styling used

```
Uncaught Error: Cannot find module "!!../../node_modules/css-loader/index.js!
../../node_modules/sass-loader/index.js!./app.scss"
    at webpackMissingModule (app.bundle.js:4494)
```
>In situation beyond our control, the node-sass module may encounters problems during the installation. To correct the situation, run the command <_npm rebuild node-sass_>