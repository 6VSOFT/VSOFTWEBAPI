# VSOFT Web API – Sales Invoice

一个网页表单,用来把销售发票(Sales Invoice)提交到 VSOFT Web API(AutoCount)。

在线版:<https://vsoftwebapi.netlify.app>

## 文件

- `sales-invoice.html`:发票表单页面。页面右上角的 **Sales Invoice V2** 按钮会跳转到 `SalesInvoiceV2.html`。
- `SalesInvoiceV2.html`:V2 页面,与 `sales-invoice.html` 相同,另有:按钮改为返回原页面;客户代码框右侧的 ▾ 下拉按钮,可从 VSOFT(`POST /api/Debtor/GetDebtor/`)读取客户列表、搜索并选择,选中后自动填入客户代码、名称和币种;每行货品代码框右侧也有 ▾ 下拉按钮,从 VSOFT 读取货品列表(依次尝试 `POST /api/V2/Item/GetItem` 和 `GET /api/Item/GetItem`),可搜索,选中后自动填入该行的货品代码、描述、单位和单价。
- `server.js`:本机小服务器,提供页面,并把 `/api/*` 请求转发给 VSOFT 网关(避免浏览器 CORS 拦截)。
- `StockTake.html`:盘点页面(从 V2 顶部的 Stock Take 按钮进入)。载入全部货品(每个单位一行)和库存余额(`POST /api/Report/Stock/StockBalance`),输入实盘数量后,把差异(实盘 − 系统)过账为 Stock Adjustment(`POST /api/StockAdjustment/`)。明细字段名默认 `ADJDTL`,可在连接设置修改。
- `netlify/functions/proxy.mts`:在线版使用的同样的转发代理(Netlify 函数)。
- `netlify.toml`:Netlify 设置,发布 `public` 文件夹。
- `public/index.html`、`public/SalesInvoiceV2.html`:上面两个页面的副本,供 Netlify 发布。改页面时两处要一起更新。

两个代理都只允许转发到 `vsoftapi.vsoft2u.my`。

## 本机运行

需要 [Node.js](https://nodejs.org) 18 或更新版本。

```bash
node server.js
```

然后在浏览器打开:

```
http://127.0.0.1:8765/sales-invoice.html
```

## 使用

1. 展开页面上的"连接设置",环境选 **Demo Server (API :9696)**。
2. 填写 **AppId**、**账号(UserID)** 和 **密码**。
   - AppId 由 VSOFT 提供,是 36 个字符的 GUID,放在登录请求的 `AppId` 请求头里。
   - AppId 和账号会保存在你的浏览器里,密码不会保存。
3. 填写发票内容(默认客户代码、货品可修改),点 **发送到 AutoCount**。

发送流程:先 `POST /api/Server/Login` 取得 Token,再 `POST /api/Invoice` 提交发票。成功后页面会显示发票号码。

## 部署到 Netlify

站点发布 `public/` 文件夹,`/api/*` 由 `netlify/functions/proxy.mts` 处理,无需额外环境变量。可用 Netlify 的 Git 连接部署,或在项目目录运行 `netlify deploy --prod`。

## 部署到 GitHub Pages

仓库设置 Settings → Pages → Build and deployment 选 **Deploy from a branch**,分支 `main`,文件夹 `/ (root)`。根目录的 `index.html` 会跳转到 `sales-invoice.html`。网址:https://6vsoft.github.io/VSOFTWEBAPI/

GitHub Pages 只放静态文件,没有转发代理,页面会直接调用 VSOFT 网关(网关允许跨域)。因为 Pages 是 HTTPS,浏览器会拦截 http:// 的 Demo Server(:9696),所以在 Pages 上只能选 Production (HTTPS :19696)。要用 Demo Server,请用 Netlify 版或本机运行。

## 注意

- `server.js` 只监听 `127.0.0.1`,仅本机可访问。
- 在线版网址是公开的,但发送发票需要有效的 AppId、账号和密码。
- 本仓库不包含任何账号、密码或 AppId。
- 发票号码留空时由 AutoCount 自动编号;填写固定号码时不能重复。
