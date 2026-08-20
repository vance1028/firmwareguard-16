# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

兼容性预览拿到固件快照后把第一个设备类别改为 legacy-v1，随后正式部署读取到的支持列表也被污染。请修复切片底层数组泄漏，使预览修改不影响仓库及原始请求。类别快照测试文件不要改，生产修复不得绕过索引改写步骤或降低重复读取的校验。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-16
- 仓库地址：https://github.com/vance1028/firmwareguard-16.git
- parent SHA：6a68bd2cd06b63917c36339aaa5b7999cd07df92

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-16.git bug-repro
cd bug-repro
git checkout --detach 6a68bd2cd06b63917c36339aaa5b7999cd07df92
go test ./internal/service -run ^TestArtifactSnapshotDoesNotShareClasses$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestArtifactSnapshotDoesNotShareClasses$ -count=1
--- FAIL: TestArtifactSnapshotDoesNotShareClasses (0.00s)
    firmware_control_contract_test.go:225: classes leaked: stored=[legacy-v1] input=[legacy-v1]
FAIL
FAIL	firmware-rollout-control/internal/service	0.006s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestArtifactSnapshotDoesNotShareClasses$ -count=1
--- FAIL: TestArtifactSnapshotDoesNotShareClasses (0.01s)
    firmware_control_contract_test.go:225: classes leaked: stored=[legacy-v1] input=[legacy-v1]
FAIL
FAIL	firmware-rollout-control/internal/service	0.250s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

题面记录的触发条件必须得到其明确要求的业务结果，原异常不再出现：兼容性预览拿到固件快照后把第一个设备类别改为 legacy-v1，随后正式部署读取到的支持列表也被污染。请修复切片底层数组泄漏，使预览修改不影响仓库及原始请求。类别快照测试文件不要改，生产修复不得绕过索引改写步骤或降低重复读取的校验。固定 main 上的 TestArtifactSnapshotDoesNotShareClasses 应稳定暴露这项业务偏差；被测模型修改后，独立 post_fix 会话执行同一条验证命令必须通过，./internal/service 中原有合法路径也保持正常。测试文件和该用例的断言不作迁就。
