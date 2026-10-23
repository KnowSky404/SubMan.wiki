# SubMan Wiki

English | [简体中文](Home.zh-CN)

SubMan manages proxy resources in one private GitHub Gist. Start with the
[user guide](User-Guide), or return to the [project overview](https://github.com/KnowSky404/SubMan/blob/main/README.md).

| Topic | English | 简体中文 |
| --- | --- | --- |
| Setup, pages, and recovery | [User guide](User-Guide) | [使用指南](User-Guide.zh-CN) |
| Development, checks, and Wiki publishing | [Development](Development) | [开发指南](Development.zh-CN) |
| Workspace deployment and repair | [Operations](workspace-v2-operations) | [运维与恢复](workspace-v2-operations.zh-CN) |
| CI and production deployment | [CI/CD](ci-cd) | [CI/CD](ci-cd.zh-CN) |
| Historical data recovery | [Legacy migration](legacy-workspace-migration) | [旧版迁移](legacy-workspace-migration.zh-CN) |
| Export protocols and limits | [sing-box export](sing-box-export) | [sing-box 导出](sing-box-export.zh-CN) |
| Trusted backend automation | [Server API](api-server-api) | [接口文档](api-server-api.zh-CN) |
| Server provisioning | [sing-box-vps integration](integrations-sing-box-vps) | [集成指南](integrations-sing-box-vps.zh-CN) |
| Product direction | [Roadmap](ROADMAP) | [路线图](ROADMAP.zh-CN) |
| Proposed API expansion | [API roadmap](api-roadmap) | [API 路线图](api-roadmap.zh-CN) |
| Contributor orientation | [Agent guide](agents-subman-agent-guide) | [Agent 指南](agents-subman-agent-guide.zh-CN) |
| Installable agent skill | [Skill](agents-subman-skill-SKILL) | [Skill 说明](agents-subman-skill-SKILL.zh-CN) |
| Release and development notes | [Changelog](Changelog) | [变更记录](Changelog.zh-CN) |

The [OpenAPI contract](https://github.com/KnowSky404/SubMan/blob/main/docs/api/openapi.yaml) is the machine-readable API source.
Health and node operations are public; browser mutations are internal.

Wiki pages are generated from the maintained documents in the main repository.
Edit those sources, keep language pairs together, and run `bun run docs:check`.
Historical [designs and plans](https://github.com/KnowSky404/SubMan/blob/main/docs/archive/README.md) retain their original language
and date-specific decisions. Current guides and source code describe present behavior.
