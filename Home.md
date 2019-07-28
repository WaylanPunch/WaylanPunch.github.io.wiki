# 为 `waylanpunch.github.io` 仓库配置个人域名

---------

## 1.购买域名

登录 [阿里云万网域名](https://wanwang.aliyun.com/domain) 购买域名：`waylanpunch.online`

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-001.PNG)

## 2.进入控制台配置域名解析

**点击控制台菜单：**

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-002.PNG)

**进入域名管理：**

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-003.PNG)

**配置域名解析：**

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-004.PNG)

**添加两条域名解析记录：**

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-005.PNG)

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-006.PNG)

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-007.PNG)

_注意：`记录值` 为 `waylanpunch.github.io` 的IP地址，通过 `ping waylanpunch.github.io` 获取。_

**两条解析记录：**

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-008.PNG)

## 3.配置`waylanpunch.github.io` 自定义域名

进入 `waylanpunch.github.io` 仓库 [Settings](https://github.com/WaylanPunch/WaylanPunch.github.io/settings) 页面，设置 `Custom domain` ：

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-009.PNG)

或者在本地Git仓库source文件夹下创建 `CNAME` 文件，内容为：

```
waylanpunch.online
```

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-010.PNG)

通过命令

```
hexo clean
hexo g
hexo d
```

Push到GitHub的 `waylanpunch.github.io` 仓库根目录：

![预览](https://raw.githubusercontent.com/WaylanPunch/WaylanPunch.github.io/master/images/github-page-domain-011.PNG)

