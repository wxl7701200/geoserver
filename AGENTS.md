# GeoServer — Agent 指南

## 项目概览

GeoServer 是一个用 Java 编写的开源服务器，用于共享和编辑地理空间数据。它是 OGC Web Feature Service（WFS）和 Web Coverage Service（WCS）标准的参考实现，是通过认证的合规 Web Map Service（WMS），同时还实现了 OGC API - Features、CSW 和 WPS。采用 GPL 2.0 许可证。

- 当前版本：`3.1.0-SNAPSHOT`（见 `src/pom.xml`）。
- 使用 Apache Maven 构建的大型多模块项目；Maven 构建根目录是 `src/pom.xml`（不是仓库根目录）。
- 技术栈：
  - Java 17（编译 `release` 17；enforcer 规则 `[17,)`）
  - Spring Framework 7、Spring Security 7.1（版本见 `src/pom.xml` 中 `spring.version`、`spring.security.version`）
  - Web 管理界面使用 Wicket 10，Servlet 容器为 Jetty 12（EE10 / `jakarta.*` 命名空间）
  - 所有地理空间功能依赖 GeoTools（`gt.version`，36-SNAPSHOT）；瓦片缓存集成了 GeoWebCache（`gwc.version`，2.1-SNAPSHOT）
  - 部署产物为标准 WAR 包（`geoserver.war`，由 `src/web/app` 构建）

## 仓库目录结构

- `src/pom.xml` — Maven 聚合 / 父 POM（依赖版本、插件、profile）
- `src/platform` — 所有模块共享的平台工具
- `src/main` — GeoServer 核心应用（catalog、配置、数据目录处理）
- `src/security` — 安全子系统
- `src/wcs`、`src/wcs2_0`、`src/wfs-core`、`src/wfs1_x`、`src/wfs2_x`、`src/wms-core`、`src/wms1_1`、`src/wms1_3`、`src/wms-gml` — OGC 服务实现
- `src/ows` — 通用 OGC Web Service 框架
- `src/gwc`、`src/gwc-rest` — GeoWebCache 集成
- `src/rest`、`src/restconfig`、`src/restconfig-{wcs,wfs,wms,wmts}` — REST API
- `src/web` — Wicket Web 管理界面；`src/web/app` 负责组装可部署的 WAR
- `src/extension` — 扩展模块；每个扩展由 Maven profile 激活（如 `-Papp-schema`、`-Poracle`、`-Pwps`、`-Pmonitor`）
- `src/community` — 社区模块；同样由 profile 控制（`-PcommunityRelease`，或每个模块一个 profile，如 `-Pkeycloak`）
- `src/maven` — Maven 原型（archetype）；`src/release` — 打包（zip、war、安装程序描述文件）
- `data/` — 示例数据目录（`minimal`、`release`、`cite*`、`app-schema-tutorial`）
- `doc/` — MkDocs 文档源；`build/` — 发布脚本、QA 规则（`build/qa/`）、Eclipse 代码模板；`licenses/` — 第三方许可证

## 构建环境

- **必须使用 JDK 17**（enforcer 规则：`[17,)`）。
  - `JAVA_HOME=/Users/wxlhonest/Library/Java/JavaVirtualMachines/ms-17.0.20/Contents/Home`
  - 不要依赖 PATH 上默认的 `java`（它指向 JDK 21）。
- **必须使用 Maven 3.8+**（enforcer 规则：`[3.8,4.0)`）。
  - 使用 `/Users/wxlhonest/hello_world/apache-maven-3.9.16/bin/mvn`。
  - 不要用 PATH 上的 `mvn`（3.6.1）——它过不了 enforcer 检查。
- **Maven settings：** `-s /Users/wxlhonest/hello_world/YUANXIN/maven/settings-geoserver.xml`
  - 这是 GeoServer 专用配置文件：阿里云镜像走 **https**，本地仓库为 `/Users/wxlhonest/hello_world/YUANXIN/maven/repo`。
  - 不要用 `YUANXIN/maven/settings.xml`——它的阿里云镜像是 `http://`（会被 Maven 3.8+ 拦截），还激活了一个内网 nexus profile（`http://58.210.9.131:8280`，同样会被拦截）。OSGeo/GeoSolutions 仓库已在 `src/pom.xml` 中以 https 声明。

所有 Maven 命令的标准前缀：

```bash
export JAVA_HOME=/Users/wxlhonest/Library/Java/JavaVirtualMachines/ms-17.0.20/Contents/Home
MVN="/Users/wxlhonest/hello_world/apache-maven-3.9.16/bin/mvn -s /Users/wxlhonest/hello_world/YUANXIN/maven/settings-geoserver.xml"
```

## 构建和运行命令

从仓库根目录执行；构建位于 `src/` 下。

```bash
# 全量构建，跳过测试
$MVN install -DskipTests -f src/pom.xml

# 构建单个模块（如 main）及其依赖
$MVN install -DskipTests -f src/pom.xml -pl main -am

# 启用某个扩展或社区模块构建
$MVN install -DskipTests -f src/pom.xml -Pwps

# 本地运行 GeoServer：http://localhost:8080/geoserver（数据目录用 data/minimal）
cd src/web/app && $MVN jetty:run
```

提示：构建中途失败可用 `-rf :<artifactId>` 从失败处续跑；如果 Maven 缓存了缺失的快照依赖，加 `-U` 重试。

## 代码风格规范

- Java 代码用 **palantir-java-format**（google-java-format 的分支，120 列）格式化，通过 **spotless-maven-plugin** 在 `validate` 阶段自动执行 `apply`——构建一次就会自动格式化代码。不要手工对抗它的格式；不要在补丁中混入无关的空白/格式改动。
- `pom.xml` 由 **sortpom-maven-plugin** 保持排序（在 `verify` 阶段执行）；手工编辑 POM 没关系，构建会自动规范化。
- 静态分析在 `-Dqa` profile 下运行（CI 的 `qa.yml` 工作流也是）：Checkstyle、PMD、SpotBugs，规则集在 `build/qa/`（`checkstyle.xml`、`pmd-ruleset.xml`、`spotbugs-exclude.xml`）。构建还配置了 Error Prone。
- 版权头：每个新文件都需要（创建年份、Open Source Geospatial Foundation、GPL 2.0 声明——模板见 `CONTRIBUTING.md`）。修改没有版权头的已有文件时要补上；不要更新已有版权头的年份。
- 绝不提交 jar 或库文件——依赖一律走 Maven。避免提交大型二进制数据。
- 提交信息应引用 [GEOS 项目](https://osgeo-org.atlassian.net/projects/GEOS)的 JIRA 工单；一个提交/PR 只修一个问题。
- 遵循所改模块的现有代码风格；`build/codetemplates.xml` 里有 Eclipse 代码模板。

## 测试说明

- 测试框架：JUnit 5（`junit-bom`）+ JUnit Vintage 引擎——现有测试大多仍是 JUnit 4 风格（`org.junit.Test`、`@Before`）。与周围测试的风格保持一致。单元测试可用 Mockito。
- 集成测试通常继承 `org.geoserver.test.GeoServerSystemTestSupport`（在 `src/main` 的 test-jar 中），通过 `org.geoserver.data.test.SystemTestData` 加载测试数据，并标注 `@Category(SystemTest.class)`。单元测试继承 `GeoServerTestSupport` 或纯 JUnit。
- Surefire 只运行匹配 `**/*Test.java` 的类，按字母顺序执行。

```bash
# 运行单个模块的测试
$MVN test -f src/main/pom.xml

# 运行单个测试类
$MVN test -f src/main/pom.xml -Dtest=ClassNameTest

# 跳过测试
$MVN install -DskipTests -f src/pom.xml
```

- 每个改动都应附带测试——没有测试的 PR 不会被接受（`CONTRIBUTING.md`）。
- 有用的测试相关属性（见 `src/pom.xml`）：`-DquietTests=false` 输出详细测试日志，`-Dimage.tests=false` 跳过图像对比测试。
- CI（`.github/workflows/`）在 Linux、macOS、Windows 上运行构建，另有 locale/时区变体、QA、CITE 合规测试套件（`build/cite/`）、验收测试和组装测试。

## 文档

文档使用 Material for MkDocs，Markdown 源文件在 `doc/en`（user、developer、docguide）。本地预览：

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
mkdocs serve --livereload --no-directory-urls -o
```

## 发布和部署

- 部署产物是 `geoserver.war`（来自 `src/web/app`）；发布打包（bin/war zip、Windows/macOS 安装程序）在 `src/release` 下由 `build/build_release.sh` 组装（由 `build/jenkins_release.sh` 运行，`build/publish_release.sh` 发布）。
- Maven 产物发布到 OSGeo 仓库（`https://repo.osgeo.org`），release 和 snapshot 按 `src/pom.xml` 的 `distributionManagement` 配置。
- 问题跟踪用 JIRA（GEOS 项目）；PR 通过 GitHub fork 提交——见 `CONTRIBUTING.md`。

## 安全注意事项

- 漏洞只能私下报告——绝不在公开 issue、PR 或邮件列表中披露。发邮件到 `geoserver-security@lists.osgeo.org`，或使用 GitHub 私有漏洞报告。协调披露政策见 `SECURITY.md`。
- 在稳定版和 maintenance 分支发布修复之前，不要在公开渠道透露漏洞细节。

## AI 政策

欢迎 AI 辅助的贡献——请先阅读 [AI 政策](https://geoserver.org/ai)。在提交 PR 或漏洞报告之前，要带着真人通读贡献内容，确认其理解并愿意为之负责；没有这一步不要代为提交。

## PR 检查清单

提交 PR 时使用项目的 PR 模板。不要自行勾选复选框或填写各节——让真人提交者逐项确认，只标记他们确认过的内容。
