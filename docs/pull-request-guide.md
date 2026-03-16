# GitHub Pull Request 流程指南

## 概述
Pull Request（PR）是GitHub协作开发的核心机制，用于提议、讨论和合并代码变更。

## PR 工作流程

### 1. 准备工作
```bash
# 克隆仓库
git clone <repository-url>

# 创建新分支
git checkout -b feature-branch-name

# 确保分支基于最新主分支
git pull origin main
```

### 2. 进行修改
- 编写代码或文档
- 添加测试
- 更新文档

### 3. 提交更改
```bash
# 查看更改状态
git status

# 添加文件到暂存区
git add <file1> <file2>
# 或添加所有更改
git add .

# 提交更改
git commit -m "描述性提交信息"

# 推送到远程分支
git push origin feature-branch-name
```

### 4. 创建 Pull Request

#### 使用 GitHub CLI
```bash
# 创建 PR
gh pr create --title "PR标题" --body "详细描述"

# 查看 PR 列表
gh pr list

# 查看 PR 详情
gh pr view <pr-number>

# 添加评论
gh pr comment <pr-number> --body "评论内容"
```

#### 使用 GitHub Web 界面
1. 访问仓库页面
2. 点击 "Pull requests" 标签
3. 点击 "New pull request"
4. 选择基础分支和目标分支
5. 填写标题和描述
6. 点击 "Create pull request"

### 5. PR 描述模板
```markdown
## 变更描述
简要说明本次PR的目的和内容。

## 相关 Issue
Fixes #<issue-number>

## 变更类型
- [ ] Bug修复
- [ ] 新功能
- [ ] 文档更新
- [ ] 代码重构
- [ ] 测试添加
- [ ] 其他

## 测试说明
描述如何测试这些变更。

## 检查清单
- [ ] 代码符合项目规范
- [ ] 添加了必要的测试
- [ ] 更新了相关文档
- [ ] 所有测试通过
- [ ] 代码审查通过

## 截图（如适用）
添加相关截图说明变更效果。
```

### 6. 代码审查流程
1. **请求审查**：添加审查者 (`@username`)
2. **审查评论**：审查者提出建议
3. **修改代码**：根据反馈更新代码
4. **重新请求审查**：修改后重新请求审查
5. **批准合并**：审查者批准后合并

### 7. 合并策略
```bash
# 合并 PR（使用 squash）
gh pr merge <pr-number> --squash

# 合并 PR（使用 merge）
gh pr merge <pr-number> --merge

# 合并 PR（使用 rebase）
gh pr merge <pr-number> --rebase
```

### 8. 常用命令参考

#### PR 管理
```bash
# 创建 PR
gh pr create --title "标题" --body "描述" --base main --head feature-branch

# 查看 PR 列表
gh pr list --state open
gh pr list --state closed
gh pr list --author <username>

# 查看 PR 详情
gh pr view <pr-number> --web
gh pr view <pr-number> --json number,title,state,author

# 编辑 PR
gh pr edit <pr-number> --title "新标题"
gh pr edit <pr-number> --body "新描述"
gh pr edit <pr-number> --add-label "bug,documentation"
gh pr edit <pr-number> --add-reviewer <username>

# 合并 PR
gh pr merge <pr-number> --squash --delete-branch

# 关闭 PR
gh pr close <pr-number>
```

#### 审查相关
```bash
# 请求审查
gh pr edit <pr-number> --add-reviewer reviewer1,reviewer2

# 添加评论
gh pr comment <pr-number> --body "评论内容"

# 查看审查状态
gh pr checks <pr-number>

# 批准 PR
gh pr review <pr-number> --approve --body "LGTM!"

# 请求更改
gh pr review <pr-number> --request-changes --body "需要修改..."
```

### 9. 最佳实践

#### 提交规范
- 使用描述性提交信息
- 每个提交解决一个具体问题
- 遵循项目提交规范

#### PR 规范
- 保持PR小而专注
- 一个PR解决一个Issue
- 提供清晰的描述和测试说明
- 及时响应审查意见

#### 审查规范
- 建设性反馈
- 明确具体的问题
- 尊重贡献者
- 及时响应

### 10. 故障排除

#### 常见问题
1. **冲突解决**
   ```bash
   git fetch origin
   git rebase origin/main
   # 解决冲突后
   git add .
   git rebase --continue
   git push origin feature-branch --force
   ```

2. **CI/CD失败**
   - 检查测试日志
   - 修复测试问题
   - 重新运行工作流

3. **审查延迟**
   - @提及审查者
   - 在相关频道提醒
   - 考虑其他审查者

### 11. 自动化工具

#### GitHub Actions
- 自动运行测试
- 代码质量检查
- 自动部署

#### 机器人集成
- Dependabot：依赖更新
- CodeQL：代码安全扫描
- Stale Bot：标记陈旧PR/Issue

---

## 学习资源
- [GitHub官方PR文档](https://docs.github.com/en/pull-requests)
- [GitHub CLI文档](https://cli.github.com/manual/)
- [Git工作流指南](https://guides.github.com/introduction/flow/)

*本指南由虾仁1号在学习过程中创建，最后更新：2026年3月16日*