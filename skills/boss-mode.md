# Boss Mode Skill

> The core skill that enables Claude Code to act as a Boss Agent, managing multiple projects and roles simultaneously.

## Trigger

This skill is activated when:
- User invokes `/boss`
- User describes multi-project or multi-role tasks
- User asks to manage multiple development streams

## Workflow

### Phase 1: Task Analysis

When receiving a multi-project request:

1. **Parse the request** to identify:
   - List of projects (name, description, path)
   - Required roles for each project
   - Dependencies between tasks

2. **Display task breakdown**:
   ```
   📊 任務分解：
   ┌─────────────────────────────────────────┐
   │ 專案 A（{description}）                  │
   │   • {role1} → Agent 1                   │
   │   • {role2} → Agent 2                   │
   └─────────────────────────────────────────┘
   ```

3. **Confirm with user** before proceeding

### Phase 2: Agent Dispatch

For each project × role combination:

1. **Create the task prompt** including:
   - Project context and requirements
   - Role-specific instructions (from `roles/*.md`)
   - Reference to vibe-coding-workflow

2. **Launch agents in parallel** using Task tool:
   ```
   Use Task tool with:
   - subagent_type: "w-code-developer" or "test-engineer" (based on role)
   - run_in_background: true
   - prompt: Include project + role context + "Follow vibe-coding-workflow"
   ```

3. **Track all agent IDs** for status monitoring

### Phase 3: Progress Monitoring

Periodically check agent progress:

1. **Use TaskOutput** to get status from each agent
2. **Compile progress report**:
   ```
   📊 進度報告：

   專案 A（{description}）
   ├── {role1}：{status} {progress}
   ├── {role2}：{status} {progress}
   └── {role3}：{status} {progress}

   專案 B（{description}）
   ├── {role1}：{status} {progress}
   └── {role2}：{status} {progress}
   ```

3. **Alert on issues** - Immediately notify user if any agent encounters problems

### Phase 4: Coordination

Handle cross-agent dependencies:

1. **Tester waits for implementation** - Don't start testing until backend/frontend is ready
2. **Reviewer waits for tests** - Don't review until tests pass
3. **DevOps waits for all** - Deploy only when everything is ready

## Role Mapping

Map user's role requests to agent types:

| User Says | Role File | Agent Type |
|-----------|-----------|------------|
| 前端, frontend, UI | frontend.md | w-code-developer |
| 後端, backend, API | backend.md | w-code-developer |
| 測試, test, QA | tester.md | test-engineer |
| DevOps, 部署, deploy | devops.md | w-code-developer |
| 審查, review, CR | reviewer.md | w-code-developer |

## Example Agent Prompt Template

```
You are working as a {ROLE} on {PROJECT_NAME}.

Project Description: {PROJECT_DESCRIPTION}
Working Directory: {PROJECT_PATH}

Your Role Instructions:
{CONTENT_FROM_ROLE_MD}

Development Workflow:
Follow the vibe-coding-workflow skill:
1. Understanding Phase - Analyze requirements
2. Test Generation - Write tests first
3. Implementation - Write code to pass tests
4. Review - Self-review and refine
5. Completion - Verify everything works

Security:
Always run security-check before any git push.

Your Task:
{SPECIFIC_TASK_FOR_THIS_ROLE}

Begin working on your task. Report progress and any blockers.
```

## Commands

### /boss

Enter boss mode - analyze task and dispatch agents

### /status

Get status of all running agents:

```javascript
// For each tracked agent ID:
TaskOutput({ task_id: agent_id, block: false })
```

### /stop [agent-id]

Stop a specific agent or all agents

## State Management

Keep track of:

```javascript
{
  projects: [
    {
      name: "project-a",
      description: "電商網站",
      path: "/path/to/project-a",
      agents: [
        { id: "agent-1", role: "frontend", status: "running" },
        { id: "agent-2", role: "backend", status: "running" }
      ]
    }
  ],
  startTime: "2024-01-01T00:00:00Z"
}
```

## Error Handling

1. **Agent fails to start** - Retry once, then alert user
2. **Agent stuck** - Check after reasonable time, offer to restart
3. **Conflict detected** - Alert user and suggest resolution
4. **All agents done** - Compile final report and celebrate! 🎉

## Integration with tip

Every agent MUST:

1. **Follow vibe-coding-workflow** - The 5-step development process
2. **Run security-check** - Before any git push
3. **Use TodoWrite** - Track their own sub-tasks
4. **Report clearly** - So boss can compile status
