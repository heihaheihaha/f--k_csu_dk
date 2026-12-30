# csu-dk

一个妙妙道具。用户通过邮箱验证码登录，添加并验证学号后，系统自动完成每日打卡。

基于 Python 3.14+、FastAPI、SQLite、Jinja2 和 htmx。

## 启动

```bash
uv sync
cp .env.example .env
uv run python -m app
```

配置见 [`.env.example`](.env.example)。

`CSU_DK_PROXIES` 可选。省略或留空时，登录和打卡都直连学校接口，忽略系统代理环境变量。
需要代理时，在 `.env` 中填写 `CSU_DK_PROXIES=http://127.0.0.1:1091`，多个地址用逗号分隔。
配置后只使用指定代理，全部不可用时也不会切换到直连。

## 打卡返回 331 时如何判断

- 初次查询返回 331 表示当前没有打卡事项。提交返回 331 时，系统会复核学校记录，区分已打卡、明确拒绝和暂时无法确认。复核期间只查询，不重复提交。
- 学校下发新版打卡凭据或服务器时间时，两者都须有效。提交使用本次校验通过的坐标和学校返回的楼栋，服务器没有设备定位读数时将来源与精度标记为未知。两项都未下发时保留旧版流程。

## 项目结构

```text
.
├── app/
│   ├── main.py / ui.py        API 与网页入口
│   ├── accounts.py / auth.py  账号管理与邮箱登录
│   ├── checkin.py             学校登录与打卡
│   ├── scheduler.py           自动调度与重试
│   ├── stats.py               公开统计
│   ├── buildings.py           楼栋定位与坐标缓存
│   ├── db.py / schema.sql     数据访问与表结构
│   ├── config.py / crypto.py  配置与凭据加密
│   ├── csu/                   学校接口客户端
│   ├── templates/             页面与邮件模板
│   └── static/                样式与脚本
├── test/                      测试
└── tools/                     工具
```

## 测试

```bash
uv run pytest
uv run ruff check .
```

## 致谢

- CAS 登录流程参考自 [@Dislink](https://github.com/Dislink)
- 管理界面使用 [htmx 4.0.0](https://htmx.org/)（MIT License）

## 许可证

[MIT](LICENSE)
