# Pomerium for TOS

Pomerium protects access to internal web apps through a reverse proxy and identity policies. This package uses the upstream Community Edition image.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. From the NAS, verify the starter route with `curl -H 'Host: demo.pomerium.test:19184' http://127.0.0.1:19184/`. The response is served by a bundled sample upstream.
2. Find the NAS directory mounted at `/data` in Docker Manager. Replace `NAS_DATA_PATH` below with that absolute path and launch a temporary shell from the NAS terminal. Edit `/data/config.yaml` using `vi`. Prepare a TLS deployment and configure the identity provider following the upstream guide. The starter listens on the NAS loopback interface and the private sample redirects to Pomerium's hosted authentication service.
3. Specify your own authenticate URL and identity provider to self-host authentication. Choose the allowed identities for each protected route before exposing it and restart Pomerium to apply any changes.
4. Back up the TOS app data directory mounted at `/data`. It contains configuration, signing material and the file-based session store. Protect its contents and verify the TOS data options before uninstalling.

The starter configuration disables the image's product analytics. Review the Community Edition eligibility and license terms for your endpoint's deployment.

```sh
docker run --rm -it --network none --user 65532:65532 -v "NAS_DATA_PATH:/data" \
  busybox:1.37.0@sha256:a7dbc319b1438115a207e11930dc4bb3e643dcb3ec0bdd694bb36cd8fad289ec sh
```

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。可在 NAS 本机通过 `curl -H 'Host: demo.pomerium.test:19184' http://127.0.0.1:19184/` 验证内置示例。

从 Docker 管理器查看 Pomerium 挂载到 `/data` 的 NAS 目录，替换上方命令中的 `NAS_DATA_PATH` 后在 NAS 终端运行，用 `vi /data/config.yaml` 配置域名、上游及访问策略。开放服务前请启用 TLS，并按上游文档配置身份提供商及允许访问的用户。私有示例使用 Pomerium 托管登录，如需自托管请配置自己的认证服务地址与身份提供商。请保护应用数据备份。默认关闭产品统计，请按照部署用途核对社区版许可条件。

[Upstream / 上游项目](https://github.com/pomerium/pomerium) · [Self-hosted authentication / 自托管认证](https://www.pomerium.com/docs/get-started/fundamentals/core/self-hosted-pomerium) · [Community Edition license / 上游许可证](https://github.com/pomerium/pomerium/blob/v0.34.2/licenses/POMERIUM-COMMUNITY-LICENSE-1.0.txt)

[Privacy policy / 隐私政策](PRIVACY.md)
