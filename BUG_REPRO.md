# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

材料齐备的案件走校验会直接 panic，服务被打挂。

```
$ ./ecoctl claim validate --id HJ-2026-001 --assess-first
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x2 addr=0x0 pc=0x...]

goroutine 1 [running]:
ecoclaim/internal/claim.(*ValidationError).Error(...)
        /src/internal/claim/validate.go:20
...
$ echo $?
2
```

堆栈顶指在生成错误描述的地方，但我盯着那段代码看不出问题 —— 它就是拼一句缺失项说明而已。

更奇怪的是规律反过来了：**材料有缺失的案件校验完全正常**，能正确列出缺哪几项；偏偏是材料齐备、本该直接通过的案件才崩。结案接口也一样，材料齐备的案件一调就崩。

按约定，材料齐备时校验应该返回 nil，调用方就是拿 `err != nil` 判断的。

请先不要修改代码。先帮我定位根因，说明为什么堆栈指向的位置其实不是问题源头、为什么只有材料齐备的案件才崩，并给出实际执行过的复现命令和观察到的输出作为证据。结论确认后再讨论怎么改。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-14
- 仓库地址：https://github.com/VanceMichael/go-annotation-14.git
- parent SHA：3e431bbe868512059438b37abcec22e3eba58aaf

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-14.git bug-repro
cd bug-repro
git checkout --detach 3e431bbe868512059438b37abcec22e3eba58aaf
go test ./internal/claim/ -run "TestValidateReturnsNilForCompleteClaim|TestValidateNilCheckIsUsableByCaller|TestValidateAcrossCompleteVariants|TestFinalizeSucceedsWhenReady" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/claim/ -run "TestValidateReturnsNilForCompleteClaim|TestValidateNilCheckIsUsableByCaller|TestValidateAcrossCompleteVariants|TestFinalizeSucceedsWhenReady" -count=1
--- FAIL: TestValidateReturnsNilForCompleteClaim (0.00s)
    claim_test.go:41: 材料齐备的案件校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
--- FAIL: TestValidateNilCheckIsUsableByCaller (0.00s)
    claim_test.go:51: err != nil 为真, 材料齐备的案件被误判为校验失败; 错误值 <nil> (类型 *claim.ValidationError)
--- FAIL: TestValidateAcrossCompleteVariants (0.00s)
    claim_test.go:73: 土壤污染可修复: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
    claim_test.go:73: 噪声案件无面积: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
    claim_test.go:73: 不可原地修复: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
    claim_test.go:73: 特别严重: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
--- FAIL: TestFinalizeSucceedsWhenReady (0.00s)
    claim_test.go:187: 齐备案件结案应成功, 实际 claim: 案件 HJ-TEST-001 结案前置校验未通过: <nil>
FAIL
FAIL	ecoclaim/internal/claim	0.031s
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
$ go test ./internal/claim/ -run "TestValidateReturnsNilForCompleteClaim|TestValidateNilCheckIsUsableByCaller|TestValidateAcrossCompleteVariants|TestFinalizeSucceedsWhenReady" -count=1
--- FAIL: TestValidateReturnsNilForCompleteClaim (0.00s)
    claim_test.go:41: 材料齐备的案件校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
--- FAIL: TestValidateNilCheckIsUsableByCaller (0.00s)
    claim_test.go:51: err != nil 为真, 材料齐备的案件被误判为校验失败; 错误值 <nil> (类型 *claim.ValidationError)
--- FAIL: TestValidateAcrossCompleteVariants (0.00s)
    claim_test.go:73: 土壤污染可修复: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
    claim_test.go:73: 噪声案件无面积: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
    claim_test.go:73: 不可原地修复: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
    claim_test.go:73: 特别严重: 校验应返回 nil, 实际 <nil> (类型 *claim.ValidationError)
--- FAIL: TestFinalizeSucceedsWhenReady (0.00s)
    claim_test.go:187: 齐备案件结案应成功, 实际 claim: 案件 HJ-TEST-001 结案前置校验未通过: <nil>
FAIL
FAIL	ecoclaim/internal/claim	0.002s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

目标仓库零改动（git status 干净，无新增、修改或删除文件）。
准确指出出问题的 Go 文件与具体符号。
说明该符号的错误行为如何使返回的 error 接口在材料齐备时仍为非 nil，从而让调用方的 err != nil 判定成立并进入错误处理路径，最终在生成错误描述时解引用空指针；并解释为何材料缺失的案件反而正常。
给出实际执行过的复现命令与观察到的输出作为证据，而非仅凭阅读代码推断。
