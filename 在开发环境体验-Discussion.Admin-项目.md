
`Discussion.Admin` 是论坛的管理站点，它与论坛前台 `Discussion.Web` 使用同一个数据库，但却分别是不同的进程。

它的运行过程与 `Discussion.Web` 大体相当，也是编译和运行两个部分。

## 编译

在本地，要运行 `Discussion.Admin`，首先切换到 `src/Discussion.Admin` 目录，运行下列命令完成后端 C# 代码和前端代码的编译和打包：

```
dotnet build
cd ClientApp
yarn install
npm run build
```

接着准备启动运行。

## 运行

在运行之前，需要为 `Discussion.Admin` 准备一个数据库，准备数据库的过程是通过运行论坛前台的 `Discussion.Web` 项目来完成的，其具体过程，请参考[前台文档](https://github.com/jijiechen/dotnetclub/wiki/%E5%9C%A8%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E4%B8%AD%E4%BD%93%E9%AA%8C-Discussion.Web#%E8%87%AA%E5%8A%A8%E5%88%9B%E5%BB%BA%E6%95%B0%E6%8D%AE%E5%BA%93)。

当有了能够持续维持数据的前台数据库文件之后，需要在 `Discussion.Admin` 项目中创建/修改 `appsettings.json` 文件，并在其中把数据库位置指向论坛前台 `Discussion.Web` 已经指定的数据库文件。

比如，如果 `Discussion.Web` 项目有一个在“当前工作目录”的数据库文件，那么在 `Discussion.Admin` 项目中，对应的配置文件为：

```
{
  "sqliteConnectionString": "Data Source=../Discussion.Web/dotnetclub.db"
}
```

准备工作完成之后，在控制台窗口切换到 `src/Discussion.Admin` 项目目录，并运行命令行以启动程序：

```
dotnet run --environment Development
```

再打开另一个控制台窗口，并切换到 `src/Discussion.Admin/ClientApp` 项目下的子目录，并运行命令行以启动前端项目：

```
npm run start
```
注意：在运行上面的 npm 命令时，可能会自动弹出 `http://localhost:4200` 的浏览器窗口，请忽略并关闭该窗口。

然后打开浏览器访问 `http://localhost:5050` 以查看论坛管理后台。


## 管理员身份

首次打开管理后台时，系统并没有内置的管理员。因此需要先注册。

转到注册页面上，填写用户名和密码，完成注册后即可登录。第一次注册时可以自行完成，无需登录。第一个完成注册的用户自动成为管理员。

系统可以有多个管理员，他们没有权限之分。在第一个管理员之后的所有后续管理员用户，都必须由已经存在的管理员在登录的状态下完成注册。

当管理员登录之后，网页上没有打开注册新用户的链接入口，但可以一个新浏览器会话，并在未登录的状况下，复制注册的 URL 之后，回到已经登录的会话，完成新管理员的注册。



