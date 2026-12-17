# 经典 Web 资源分发维护

本维护线的清单和许可问题请提交到公开仓 `dusdong/bower-abp-resources`。本仓维护 [package.json](package.json)、[LICENSE](LICENSE) 和分发来源。脚本、样式与声明在经典仓 `dusdong/aspnetboilerplate` 的 `src/Abp.Web.Resources/Abp/Framework` 修改。旧 Gulp 流程和本仓资源副本不参与维护版制包。

集成分支为 `master`，任务使用 `codex/<任务>`。发行仓分别以 `abp-web-resources` 和 `aspnetboilerplate` 的 gitlink 固定两个公开来源。按固定提交具名检出，禁止在分离 HEAD 验收。发行维护者核对许可、清单和资源字节，离线制包后复验声明、加载顺序、全局 API、Cookie 和实时连接。资源包与 Angular 适配器分别审批发布。失败时暂停切换，在独立具名分支恢复上次已验的两项提交、归档和锁，复测同一消费入口。

以下保留上游安装、问题跟踪和贡献说明。

# 上游问题跟踪（Important）

Issues of this repository are tracked on https://github.com/aspnetboilerplate/aspnetboilerplate. Please create your issues on https://github.com/aspnetboilerplate/aspnetboilerplate/issues.

# bower-abp-resources
Bower package for ASP.NET Boilerplate web script and style resources.

## Installation

npm:
```bash
npm install abp-web-resources --save
```

bower:
```bash
bower install abp-web-resources --save
```

## Contribution

Please send PRs to https://github.com/aspnetboilerplate/aspnetboilerplate repository since this is a copy of this folder: https://github.com/aspnetboilerplate/aspnetboilerplate/tree/dev/src/Abp.Web.Resources/Abp/Framework
