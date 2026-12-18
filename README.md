# 经典 Web 资源分发维护

本维护线的清单和许可问题请提交到公开仓 `dusdong/bower-abp-resources`。本仓维护 [package.json](package.json)、[LICENSE](LICENSE) 和分发来源。脚本、样式与声明在经典仓 `dusdong/aspnetboilerplate` 的 `src/Abp.Web.Resources/Abp/Framework` 修改。旧 Gulp 流程和本仓资源副本不参与维护版制包。

集成分支为 `master`，任务使用 `codex/<任务>`。发行仓分别以 `abp-web-resources` 和 `aspnetboilerplate` 的 gitlink 固定两个公开来源。按固定提交具名检出，禁止在分离 HEAD 验收。发行维护者核对许可、清单和资源字节，离线制包后复验声明、加载顺序、全局 API、Cookie 和实时连接。资源包与 Angular 适配器分别审批发布。失败时暂停切换，在独立具名分支恢复上次已验的两项提交、归档和锁，复测同一消费入口。

## 经典全局脚本与 Cookie

使用上游 `abp-web-resources@6.1.0` 时，编译引入 `Abp/Framework/scripts/abp.d.ts`，运行时先加载同目录的 `abp.js` 一次，再加载依赖它的扩展和应用配置。读取会话和权限前应等待配置就绪。声明文件不会初始化全局 `abp`。

| 默认 Cookie 名 | 含义与作用域 |
| --- | --- |
| `Abp-TenantId` | 租户选择提示。传入真值时，`abp.multiTenancy.setTenantIdCookie` 按 `abp.appPath`（默认 `/`）和 `abp.domain` 写入，期限为 5 × 365 天。传入假值时按路径写过期项，不指定域。 |
| `Abp.AuthToken` | 访问凭据。`abp.auth` 按应用路径和域写入，省略到期时间时按会话保存。 |
| `Abp.AuthRefreshToken` | 刷新凭据，与访问凭据分别写入和清空。清空操作写入空值，不会注销服务端会话。 |

同名 Cookie 可能存在于不同路径或域。读到租户选择不能证明当前会话身份或授权，须向服务端核实。维护注释和示例时只说明键和作用域，不记录凭据值。

**声明兼容性。** 6.1.0 的 `abp.multiTenancy.getTenantIdCookie()` 声明返回 `number`，运行时在缺值或空串时返回 `null`，其余输入经 `parseInt` 解析，可能只解析数字前缀或得到 `NaN`。调用方须处理缺值，不能用该函数校验原文。若要调整声明或解析规则，先在经典仓的手写源码和声明中评估现有调用方及严格空值检查的兼容性，验证后再按固定来源同步分发。不要直接修改本仓脚本副本或压缩文件。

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
