# Blood 重写状态

- 工作树：`/workspace/xsql-blood`
- 分支：`blood-rewrite`，基于 `a2616d2e411509ba5fb2be28bd4ecd44ae841e60`
- 上一版本地提交：`85fd2c39354e06e0aec32ae25b0a08c0f873aed7`
- 2026-12-28：按 Blood 规范重构为 7 个能力子目录、拆分 `main.blood` 与 `*_tests.blood`、补齐 `workspace.blood`/`package.blood`/CI/xsql 配置与 `blood lint` 清零。未开 PR，未改 main。`/workspace/xsql-test` 仍在 `combined-pr85v2`。
- 实现目录：`blood/`

## 2026-12-28 切换原生 JSON/YAML 编码

用户 2026-12-28 确认不要求与 Go 输出逐字节一致，以语义与行为一致为准，同意将手写 JSON/YAML 编码替换为 Blood 0.0.23 原生库。

- **JSON 编码切换为原生 `std.json`**：
  - `output/json_value.blood`：新增 `to_std_json`（使用 `std.json.object()`、`std.json.Value`），`encode_json` / `encode_json_line` 改为调用 `std.json.encode`；删除手写 `push_json`、`push_json_string`、`push_hex4`、`hex_digit`、`utf8_width`、`push_float`。`stats/store.blood` 写 JSONL 统计记录随之自动走原生 `std.json.encode`。
  - `output/render.blood`：`encode_indent_json` 改为调用 `std.json.encode_pretty`，删除手写 `push_indent_json` 与 `indent`。
  - `mcp/server.blood`：`profile_enum_json` 改为通过 `std.json.Value.List` + `std.json.encode` 生成，不再手写 JSON 数组与字符串转义。
  - 保留内部有序 `Json` 类型与基于原生 `std.json.Cursor` 的 `output/json_parse.blood`。
- **YAML 输出与配置回写切换为原生 `std.json.encode -> yaml.parse -> yaml.emit`**：
  - `output/render.blood`：新增 `encode_yaml_value`，`encode_yaml` 改为走 `std.json.encode` → `yaml.parse` → `yaml.emit`；删除手写 `yaml_plain_ok`、`push_yaml_scalar`、`yaml_is_scalar`、`push_yaml_scalar_value`、`push_yaml`。
  - `config/write.blood`：`emit_config` 改为用 `std.json.object()` 组装完整配置（含 `ssh_proxies`、`profiles`、`mcp`、`web.http`、`stats`）后调用 `encode_yaml_value`；删除手写 `yaml_quote`、`bool_text` 与字符串拼接逻辑。`config init` 仍写出带注释的静态模板 `CONFIG_TEMPLATE`。
- **2026-12-28 原生 JSON/YAML 验证结果**：
  - `blood check`：`ok: check`
  - `blood test`：`33 passed, 0 failed`（新增 `output_tests.blood` 与 `config_tests.blood` 共 4 项往返测试，覆盖 compact/pretty JSON、YAML 特殊标量 `yes/no/true/false/null/~/123/-42/3.14/""/quotes/<>&/换行/中文`、`config init` + `config set` 与 `web.http` 字段保留）
  - `blood lint`：`ok: 0 lint findings`
  - `blood build xsql.main`：通过
  - 本地 PostgreSQL `127.0.0.1:55432` 与 Go 基线对比：`profile list`、`profile show`、`query`（含特殊字符与类型）、`schema dump`、`stats`（JSON）、只读拒写（exit 4）、缺失 profile（exit 2）以及 `config init/set` 回写后由 Go 与 Blood 读取，解析结果与退出码均一致（注：`yaml.emit` 遵循 YAML 1.2.2，`yes/no` 不加引号，Go `gopkg.in/yaml.v3` 与 Blood `yaml.parse` 均按字符串读回，仅 YAML 1.1 解析器如 PyYAML 会将其视为布尔；`stats -f yaml` 中 Go 因 struct 缺 yaml tag 输出 `avgms`，Blood 输出 `avg_ms`，属既有差异）。

## 2026-12-28 目录规范重构与配置补齐

- **目录与模块化重构**（遵循 `docs/style.md`，保持单一 `namespace xsql`，无多余子 `package.blood`，无 `util/misc/helpers/common`）：
  - 顶层入口精简为 `blood/xsql/main.blood`（约 20 行），拆分原 643 行入口为 `cli/dispatch.blood` 与 `cli/handlers.blood`。
  - 按能力拆分为 7 个纯子目录：`cli/`、`config/`、`db/`、`output/`、`errors/`、`stats/`、`mcp/`。
  - 原 `cli.blood` 中 8 个裸 `struct`/`enum` 补齐 `priv` 可见性修饰。
  - 测试按模块就近拆分并扩充为 6 个 `*_tests.blood`（`cli/cli_tests.blood`、`config/config_tests.blood`、`db/readonly_tests.blood`、`output/output_tests.blood`、`errors/errors_tests.blood`、`stats/stats_tests.blood`），共 29 项测试。
- **Blood 工程与 CI 配置补齐**：
  - `blood/workspace.blood` 固定 `toolchain: "0.0.23"`。
  - `blood/xsql/package.blood` 显式声明最小能力集 `caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]`。
  - `.github/workflows/ci.yml` 新增独立 `blood` job（基于 `anomalyco/blood/.github/actions/setup-blood@v0.0.23`），运行 `blood check`、`blood test`、`blood lint`、`blood build xsql.main`，不影响既有 Go CI。
  - 清理全部 `blood lint` 告警与建议，当前 `blood lint` 为 `ok: 0 lint findings`。
- **xsql 配置能力补齐**：
  - `config/load.blood` 与 `config/write.blood` 补齐 `web.http.addr`、`web.http.auth_token`、`web.http.allow_plaintext_token` 的读取与完整回写（`config set` 不再清空 `web` 配置块），并修复 `yaml_quote` 的转义与特殊标量引号处理。
  - `resolve_config` 参数收拢为 `ResolveOptions` 结构；新增 `resolve_stats_config` 与 `parse_env_bool`，补齐 `XSQL_STATS_LOG_SQL` 与完整 `ParseBool` 语义（CLI 与 MCP 均生效），同时 `XSQL_MCP_UNSAFE_ALLOW_WRITE` 对齐完整 `ParseBool` 语义。
  - `main.blood` 接入 `std.sys.Stdio.is_tty(1)`，补齐 `auto` 格式的原生 TTY 检测（非 TTY 输出 JSON，TTY 输出 Table/缩进人类可读格式）。
- **2026-12-28 验证结果**：
  - `blood check`：`ok: check`
  - `blood test`：`29 passed, 0 failed`
  - `blood lint`：`ok: 0 lint findings`
  - `blood build xsql.main -o xsql/xsql`：`ok: built xsql.main -> xsql/xsql`
  - 端到端实测：`config init`、`config set`（含 `web` 配置无损保留）、`auto` 格式非 TTY/伪 TTY 切换，以及本地 PostgreSQL `127.0.0.1:55432` 与 Go 基线对比（`query`、`profile show`、`profile list` 全部 MATCH）。

## 2026-12-26 CLI 改为 cli.Command

用户 2026-12-26 00:33（Asia/Shanghai）决定：「文案不完全一致可以接受，只要语义和 exitcode 能对齐就行，尽量用原生的」。

- 新增 `blood/xsql/cli.blood`：用 `@derive(cli.Command)` 声明命令树（全局 flag、子命令、各命令 flag、位置参数）。解析、子命令分发、flag 取值、帮助文本和用法错误都由 `std.cli` 完成，再映射到原来的 `Cli` 结构，命令处理逻辑不变。
- `blood/xsql/main.blood`：删除手写的 `flag_value`、`split_flag` 和手写 `parse_cli`。帮助改为输出原生帮助。原来手写的 cobra 风格 `help_text()` 只作为兜底保留。
- 为对齐 Go/pflag 的语义，保留两处很小的适配，都不是手写解析器：
  - `-f=json`、`-p=dev` 这种「短 flag 后紧跟 =」的写法，pflag 把 = 当分隔符，Blood 原生按 clap 规则把 = 当作值的一部分。解析前只把这一种写法改写成 `--format=` / `--profile=`，`--` 之后不改。
  - 布尔 flag 声明为带 `default_missing: "true"` 的可选值选项，这样原生解析接受 `--flag=false`；取值按 pflag 的 `strconv.ParseBool` 写法（true/false、TRUE/FALSE、True/False、t/f/T/F、1/0）判断，非法值是用法错误，退出码 10。
- 语义对齐：`profile`、`schema`、`config`、`mcp` 不带子命令或子命令未知时，与 cobra 一样打印该命令帮助并退出 0（用 root 变体接收多余位置参数后输出原生帮助）。`help` 与 `completion` 作为原生命令加入。`stats` 的 `-p/--profile` 仍是统计过滤条件，不当作配置 profile。query、profile show、config set 的参数个数不对时退出 10。
- 用法错误仍走 xsql 的错误信封（`XSQL_INTERNAL`，退出码 10），message 使用原生 cli 的说法。错误格式优先用原生 prescan 找到的 `-f/--format`。

### 2026-12-26 对比结果

- `blood test`：16 通过，0 失败（新增 9 个 CLI 测试）。`blood check`、`blood build` 通过。
- `bash /tmp/xsqlcmp/compare.sh`：41 项 MATCH。3 项 DIFF：`q_types` 只因 `now()` 时间不同，退出码都是 0；`unknown_cmd` 与 `unknown_flag` 只是文案不同，退出码都是 10。
- 另用约 120 组 CLI 输入对比 Go 基线（帮助、未知命令、未知 flag、缺 flag 值、缺参数、多余参数、非法数值、布尔 `=value`、短 flag `=` 写法、stats -p、completion、延后命令的 flag 等）。退出码不一致的只有两处：
  - `stats log --limit -5`：Go 基线 panic，退出码 2；Blood 正常输出，退出码 0。这是 Go 侧缺陷，Blood 不模拟 panic。
  - `--help -f yaml`：cobra 把 `-f` 当作 help 的参数，报未知命令 `yaml`，退出码 10；Blood 原生 `--help` 直接打印帮助，退出码 0。
- 文案差异示例（退出码两边相同）：
  - `nope -f json`：Go `unknown command "nope" for "xsql"`；Blood `unrecognized subcommand 'nope'`；退出码 10。
  - `query -f json --nope x`：Go `unknown flag: --nope`；Blood `unexpected argument '--nope' found`；退出码 10。
  - `query --max-rows`：Go `flag needs an argument: --max-rows`；Blood `a value is required for '--max-rows <N>' but none was supplied`；退出码 10。
  - `query --max-rows abc x`：Go `invalid argument "abc" for "--max-rows" flag: ...`；Blood `invalid value 'abc' for '--max-rows <N>': expected a whole number`；退出码 10。
  - 帮助文本：Blood 使用原生 cli 的帮助排版。

## 已实现

- CLI：`query`、`schema dump`、`profile list/show`、`config init/set`、`stats`、`spec`、`version`
- MCP：stdio 与 Streamable HTTP（Bearer 鉴权、initialize、tools/list、六个工具）
- 输出：json、yaml、table、csv、auto。成功/失败信封含 `ok`、`schema_version`
- 安全：默认只读（静态检查 + 只读事务）、写操作双重授权、密码脱敏
- 行数限制、错误码与退出码、错误提示、`--attr` 统计记录（含 SQL 与 attrs）
- PostgreSQL 直连：IPv4、IPv6、Unix socket、SCRAM。查询超时通过启动参数 `statement_timeout`
- 数据库边界：`service Database`，线上 `Database.Live`，测试 `Database.Fake`

## 测试

```
cd /workspace/xsql-blood/blood && blood test
ok listed=0 picked=7 executed=7 passed=7 failed=0 skipped=0 refused=0
```

测试使用 `Database.Fake`、`std.sys.MemFs`、`std.sys.Env.Test`、`std.sys.Clock.Test`。没有声称 mock 是自动的。

`blood check` 与 `blood build` 通过。

## 与 Go 基线对比

本地 PostgreSQL 17.12，`127.0.0.1:55432` / `::1:55432`，Unix socket `/workspace/xsql-blood-build`。Go 二进制由 a2616d2 构建。

`bash /tmp/xsqlcmp/compare.sh`：

- 一致：version json/yaml/table；spec json/yaml/table；profile list json/table/yaml；profile show json/yaml；缺失 profile 退出码 2；query json/yaml/csv/table；截断 json/csv/table；只读 INSERT 四种格式退出码 4；未知表/列退出码 5；多语句、非法语句退出码 4；写授权缺失退出码 4、双重授权成功退出码 0；schema dump json/table/yaml；stats json/table/log；非法格式退出码 2；缺参数、未知命令、未知 flag 退出码 10；max-rows -1、无 profile 退出码 2；csv 引号；yaml 字符串引号。
- `q_types` 脚本差异只来自 `now()::timestamp` 两次执行的时间不同。去掉 now() 后类型输出一致：int、float、bool、null、bytea、date、固定 timestamp、非法 UTF-8 bytea。
- IPv6 与 Unix socket：`select 1` 的 JSON 与退出码 0 一致。
- 查询超时：两边退出码 5、`XSQL_DB_EXEC_FAILED`。提示文案不同，见下。
- config init/set：成功输出除路径外一致，生成文件一致；重复 init 退出码 2 且错误结构一致。
- stats 记录：cmd、profile、ok、sql、attrs 一致；时间戳格式同为本地 `+08:00`，具体时刻和 duration 因运行不同。
- MCP stdio：profile_list、query、只读拒绝、schema_list_tables、schema_describe_table、profile_show、schema_dump 的工具文本完全一致。
- MCP HTTP：initialize 200 并返回 `Mcp-Session-Id`，initialized 202，profile_list/query 工具文本一致；错误 token 401 `unauthorized`，缺 Authorization 401 `authorization header is required`。

## 剩余缺口

### 用户说先不做

- MySQL 连接适配器
- SSH 客户端与 `xsql proxy`
- 系统钥匙串，以及读取 `keyring:` 密钥
- Web 连接
- 依赖 `ssh_proxy` 的 profile

这些命令或 profile 会明确报错，不会调用 Go 二进制。配置仍可保存这些字段。允许明文时明文密码可用。

### 有差异

- MCP initialize 能力：Go 声明 `logging` 和 `tools.listChanged`；Blood 的 mcp 包只声明 `tools`。
- MCP `tools/list` 顺序：Blood 按名称排序，`schema_describe_table`、`schema_dump`、`schema_list_tables` 的顺序与 Go 不同。schema 字段顺序也不同，语义相同。
- MCP JSON-RPC 字段顺序：Blood 把 `id` 放在末尾，Go 放在前面。
- 查询超时提示：Go 的 category 提示是网络超时；Blood 因 SQLSTATE 57014 提示查询取消或锁超时。
- CLI 已改为原生 `cli.Command`（2026-12-26）。仍有的边缘差异：`--help -f yaml` 退出码与 cobra 不同；`-f=json` 依赖一处短 flag 改写。错误格式方面，`version --bogus -f yaml` 中 Go 在遇到未知 flag 时停止解析，输出 JSON；Blood 的 prescan 会看到后面的 `-f yaml`，输出 YAML。退出码相同。
- Unix socket 连接关闭 TLS（`sslmode=disable`），因为 pkg/pg 会把 socket 路径当成 TLS server name。Unix socket 上的 TLS 未实现。
- 工作目录取环境变量 `PWD`，因为包不能使用需要 FFI 的 `std.sys.cwd()`。

### 做不到或未做

- MD5 认证：pkg/pg 拒绝 MD5。
- TLS 1.3 only、无客户端证书、`sslmode=verify-ca`：受 pkg/tls / pkg/pg 限制。
- 查询取消协议未实现；超时靠 `statement_timeout`。
- Streamable HTTP 的 GET SSE 未实现，GET 返回 405。POST JSON 响应已与 Go 的 JSONResponse 路径对比。
- DSN 字段未作为连接串解析。

## 阻塞

无。私有 PostgreSQL 仍在 55432 运行。早先探测写出的 `/home/box/.config/xsql/xsql.yaml` 仍在，删除未获批准，未删除。
