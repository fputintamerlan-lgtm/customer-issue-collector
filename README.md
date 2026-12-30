# 客户问题采集员工端

在员工电脑上识别微信客户群里的问题，上报到公司自己的客户问题广场。

**[下载最新版](https://github.com/fputintamerlan-lgtm/customer-issue-collector/releases/latest)**，选择名称以 collector 开头的 zip 文件。

## 使用前需要准备

- 登录个人微信的电脑，已安装 TraceMemo 和 Node.js 24
- 管理员提供的广场网址和这台电脑的设备码

只有安装包无法使用。没有管理员签发的设备码，程序不能上报，也看不到任何工单。

## 安装

1. 下载 zip 并解压整个文件夹。
2. 先看里面的「员工必读.txt」。
3. Mac 双击「启动自动采集.command」，Windows 双击「start-auto.cmd」。
4. 按网页提示填写 TraceMemo Token、群名关键词、网址和设备码。

只采集已获准上报的客户群。设备码和 Token 不要发给别人，也不要发到本仓库的 Issues。
