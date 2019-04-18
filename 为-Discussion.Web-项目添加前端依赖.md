`Discussion.Web` 项目的前端位于 `src/Discussion.Web/wwwroot` 目录。项目的 HTML 前端页面所使用的依赖都位于 `lib` 子目录中。如果要添加依赖，你需要：

1. 进入 `lib` 子目录
2. 使用 `yarn add <npm_pkg_name>` 的方式添加一个新的依赖项
3. 如果有必要，进入上级目录，编写对应的 webpack 配置，并在对应的页面中导入添加的模块