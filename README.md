# 弑神归来 · 神器传说宗门攻略

《神器传说》宗门玩法攻略站。单页静态站点，入口文件为 `index.html`，CSS 与 JavaScript 全部内联，
无外部资源依赖、无构建步骤，可直接部署至任意静态托管服务。

## 在线浏览

| 地址 | 用途 | 游客访问 |
| --- | --- | --- |
| https://shenqi-zongmen-guide.app.workbuddy.host/?sharecode=C4HTKYZ4A6 | 主站，内容与本仓库 `index.html` 同步 | 支持 |
| https://cnb.cool/shishenguilai/shenqi-zongmen-guide | CNB 源码仓库 | 支持 |

主站链接可直接分享至宗门群，无需登录，长期有效。

## 内容结构

| 板块 | 内容 |
| --- | --- |
| 卷首 | 宗门战时间线、积分机制、区域与档位、官方兑换码 |
| 八派流派 | 八套对战流派、克制关系，可点入详情面板查看配置 |
| 器灵 / 灵兽 | 按颜色分类的图鉴与特性词条 |
| 仙术 / 功法 / 法宝 / 法相 / 神通 | 各系统图鉴、机制与搭配说明 |
| 推山海 · 残阵 | 山海冲层与残阵幻境的配置思路 |
| 幸运大转盘 | 同门名录，抽取本周五位长老 |

## 本地预览

直接用浏览器打开 `index.html`，或在本目录启动静态服务器：

```bash
python3 -m http.server 8686
```

## 静态托管部署

### GitHub Pages

1. 新建公开仓库，将本目录推送至 `main` 分支；
2. 仓库 **Settings → Pages → Build and deployment → Deploy from a branch**，选择 `main` 与 `/ (root)`，保存；
3. 访问 `https://<用户名>.github.io/<仓库名>/`，推送后自动重新部署。

根目录已放置 `.nojekyll`，避免 Jekyll 构建介入。页面使用 hash 路由且无外部资源引用，
部署于仓库子路径下可正常工作。GitHub Pages 面向国内访客时线路质量不稳定，建议作为备用镜像。

若将仓库命名为 `<用户名>.github.io`，推送至 `main` 后 Pages 自动启用，访问地址为
`https://<用户名>.github.io/`，无需在设置中手动开启。

### CNB 云原生开发预览

仓库已配置 `.cnb.yml`，采用「云原生开发 · 仅预览模式」。进入仓库页面，点击右上角
「云原生开发」，平台将启动静态服务器并打开预览页面（端口 8686）。该入口需 CNB 账号登录，
且为临时环境（最长 18 小时），仅供开发调试，不作为对外分享链接。

### 关于 Gitee Pages

Gitee Pages 服务已于 2024 年 5 月由官方下线（`gitee.io` 现仅显示服务下线通知），
官方在 git-osc 反馈中明确回复「暂无具体计划再次上线」，因此不再作为发布渠道。

## 更新方式

修改 `index.html` 后提交并推送即可：

```bash
git add index.html
git commit -m "更新攻略内容"
git push
```

如同时配置多个远端，逐一推送：

```bash
git push origin main     # CNB
git push github main     # GitHub Pages 自动重新部署
```

## 说明

游戏版本更迭较快，本站全部数值、名称与机制以游戏内实际显示为准。
