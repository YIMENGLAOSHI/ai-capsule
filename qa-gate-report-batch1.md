# 质量门禁核查报告 · 第一批（10 仓样板批次）

核查日期：2026-12-15　范围：score-universal-ir、sylva-ctia、sylva-sfra、sylva-sva、
sylva-vea、flora-vcell-audit、ai-capsule、seam-audit、product-forge、ria-instruments。

方法：逐仓读 workflow → 本地用等价命令复跑（python 3.13 + 各仓 requirements）→ 只改 CI/依赖/安全元数据 →
一仓一提交 → 推送后核对 GitHub Actions 实际 job 与 step 结论。未改任何业务逻辑、未改测试内容。

## 结论总表

| 仓库 | CI 原状 | 本次改动 | commit | CI |
|---|---|---|---|---|
| score-universal-ir | **整条失效**（workflow YAML 解析失败，0 job） | 修 step name 引号 | `1c9020d` | success |
| sylva-ctia | 跑 2 个可移植测试，另 4 个未接入 | 接入 test_ensemble_deployment.py | `5a01e71` | success |
| sylva-sfra | 跑 compileall + grim.py 自测 | 接入 table_grim_v2.py --selftest | `0dff89e` | success |
| sylva-sva | compileall + sva_audit --selftest（真实门禁） | 无（已达标） | — | success |
| sylva-vea | compileall + vea_audit --selftest（真实门禁） | 无（已达标） | — | success |
| flora-vcell-audit | 只跑 vcell_killtest 自测 | 接入 celleval_vcc_audit selftest | `dcfc9df` | success |
| ai-capsule | unittest discover（3.11/3.13） | 无（零第三方依赖，无需清单） | — | success |
| seam-audit | pytest（3.11/3.13） | 无（已达标） | — | success |
| product-forge | pip install .[dev] + pytest | 无（已达标） | — | success |
| ria-instruments | 只跑 instruments/lib.py selftest | 接入 2 个判据复算件自测 | `eedd826` | success |

## 1. CI 是否真跑测试

- 全批 10 仓**没有任何 echo 占位**的测试步骤；唯一 echo 出现在 ria-instruments 的
  `compileall` 之后（`echo "compileall OK"`），前面确有真实 compileall。
- **score-universal-ir 是唯一真故障**：`.github/workflows/ci.yml` 第 44 行
  `- name: score lint (14 suites: 每小节时值 == 拍号)` 的冒号+空格被 YAML 当成映射分隔符，
  PyYAML 报 `mapping values are not allowed here`。GitHub 因此判定 workflow 无效，
  12:39 起连续 4 次 run 均为 startup failure（`total_count=0`，一个 job 都没有）。
  该 workflow 是 `b55358d` 新加的，也就是说**新加的门禁从未真正跑过一次**。
  修复仅为该 name 加引号，步骤命令与断言未动；修复后完整跑通 9m28s（pytest 80s、
  score lint 7m43s、midi qa 1s），pytest 1065 passed / 11 skipped / 3 deselected。
- 其余 5 个改动仓的新增步骤在 GitHub 上均确认 `success` 且 step 名称出现在 job 明细中
  （不是被条件跳过）：`extractor selftest`、`claim-structure selftest`、
  `claim-criteria selftests`、`portable tests`。

## 2. 依赖清单 / 锁文件

- 逐仓比对 import 与 requirements：
  - score-universal-ir：numpy / scipy / soundfile / pyloudnorm / Pillow 全部有实际 import；
    torch 单独放 `requirements-torch.txt` 且代码里全是惰性 import，CI 不装也全绿——分层正确。
  - sylva-ctia numpy、sylva-sfra numpy、sylva-sva numpy、sylva-vea numpy+pandas、
    flora-vcell-audit numpy+pdfplumber+pypdf、ria-instruments requests、seam-audit pytest：
    与 import 一一对应，无多余声明、无缺失。
  - ai-capsule：**零第三方 import**（argparse/json/hashlib/zipfile 全标准库），
    `dependabot.yml` 已只声明 github-actions 并注明原因。故不补空 requirements
    （补空文件只会制造假清单，违反最小改动）。
  - product-forge：pyproject 里 jsonschema / PyYAML / python-docx / Pillow + dev(pytest, ezdxf)
    与实际 import 一致。
- 全批均为保守下界（`>=`），没有猜测精确版本、没有伪造 lock 文件。
- product-forge 的 `actions/checkout@v7`、`setup-python@v7`、`upload-artifact@v7` 起初可疑，
  经查为真实最新版（v7.0.1 / v7.1.0 / v7.0.2），不需要降级。

## 3. 安全元数据

10 仓均已有 `SECURITY.md` + `.github/dependabot.yml`（pip 与 github-actions 双生态，
ai-capsule 为纯标准库故只有 github-actions）。无缺失，未重复添加。

## 4. 未验证项（NOT_VERIFIED，如实记录，未为变绿而跳过）

| 仓库 | 项 | 原因 |
|---|---|---|
| score-universal-ir | tests/test_mutation.py 2 个用例、tests/test_playability.py 1 个用例 | 依赖 `.gitignore` 的 artifacts/ 渲染产物，干净 checkout 不存在；CI 内显式 deselect（原有注释已声明）。若要让它们进 CI，需把 pipeline/生成步骤排到 pytest 之前，属结构性改动，本批未动。 |
| sylva-ctia | test_fulltext / test_fulltext_control / test_xref | 硬编码 `D:\CTIA\data\audit_dataset.json`，数据未入库，Linux 取不到 |
| sylva-ctia | test_orchestrator | 无 `RELAY_API_KEYS` 时打印 SKIP 后 exit 0（自跳过，非通过） |
| sylva-sfra | grimmer.py --selftest、f4_testability.py | 按自身验收判据当前输出 FAIL（GRIMMER 扰动 SD 检出率不足；F4 零误报条件未满足），脚本结论即 "do not use on real data"。接入必红，保持研究结论原样并在 workflow 注释写明 |
| ria-instruments | seiberg_witten_* 系列 | 需 requests 联网访问 GitHub API，CI 未接入（smoke.yml 也不装 requirements.txt，因现有步骤均为标准库） |
| sylva-sva / sylva-vea | 各 case 复算脚本（sva_case2/3/4/5、vea_case3_*） | 属实验脚本（依赖 data/ 与落盘产物），不是自检入口，未接入 |
| product-forge | 无 | 本地 `pytest` 589 项 exit 0；main 分支 CI success |

## 5. 其他说明

- 一仓一提交、`ci:` 前缀，全部直接推 main（各仓历史即如此），各仓工作树结束后均 clean，
  无 detached HEAD。
- 未出现、未使用任何访问令牌（git 认证走 `gh auth git-credential`，令牌不落盘不入日志）。
- 后续批次建议优先级：仍以「workflow 能否解析 + 新增门禁是否真跑」为首查项——本批
  10 仓里就有 1 仓的新门禁因 YAML 语法从未运行，这类"绿着但没跑"的假象最值得先扫。
