# GitHub 外部见证仓库（模板，未推送）

用途：为每批研究提供服务端时间见证。commit 时间由 GitHub 服务器记录，
证明登记表在该时间已存在；哈希证明本地文件与登记内容一致。

## 目录结构
```
github_witness/
├── README.md
├── studies/
│   └── <研究编号>/
│       ├── registration.json   # 登记表（哈希+时间+见证信息）
│       └── preregistration.md  # 预注册公开版（脱敏）
├── templates/
│   └── registration_template.json
└── scripts/
    ├── pre_submit_check.py     # 提交前检查：隐私扫描+哈希重算+字段完整
    └── post_submit_verify.py   # 提交后验证：本地文件与登记哈希一致
```

## 公开与隐私边界（硬规则）
- 只公开：研究编号、预注册公开版、四类文件哈希、提交时间、评估结论摘要。
- 永不公开：账户信息、邮箱、密钥/token、持仓与资金、完整交易策略代码与参数、
  原始预测明细（如含策略细节）、任何 Hank 个人信息。
- 预测文件/模型代码/数据本体只留哈希，不上传内容；除非 Hank 明确授权。
- 提交前检查脚本自动扫描敏感词与密钥格式，命中即拦截。

## 操作流程（Hank 确认后执行）
1. 本地完成预注册与预测，witness.py register 生成登记表。
2. 复制登记表到 studies/<编号>/registration.json，预注册脱敏版放同目录。
3. 运行 scripts/pre_submit_check.py <编号>，全部通过才可提交。
4. git add + commit（信息格式：witness: <研究编号>）+ push 到 Hank 指定仓库。
   推送属对外发送，每次推送前给 Hank 看 diff，他确认后执行。
5. 记录 commit SHA 与 GitHub 时间回登记表。
6. 揭晓后运行 scripts/post_submit_verify.py <编号>，重算本地文件哈希与登记比对。

## 发现修改与失败处理
- 校验不一致：立即停止该研究结论发布，查明是文件误改还是登记错误，在研究编号下追加 incident.md 说明，不删除历史 commit。
- 推送失败：不重试超过3次，报告 Hank 卡点；见证未完成前不揭晓结果。
- 登记错误：旧编号作废并公开标注，新编号重新登记，不覆盖、不 force push、不改历史。
