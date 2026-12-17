<template>
  <div class="app">
    <header class="header">
      <h1 class="title">📝 Todo List</h1>
      <p class="subtitle">管理你的每日任务</p>
    </header>

    <!-- 输入框区域（静态展示） -->
    <div class="input-bar">
      <input
        type="text"
        class="todo-input"
        placeholder="添加新的待办事项..."
        disabled
      />
      <button class="add-btn" disabled>添加</button>
    </div>

    <!-- 筛选标签（静态展示） -->
    <nav class="filters">
      <span class="filter active">全部</span>
      <span class="filter">进行中</span>
      <span class="filter">已完成</span>
    </nav>

    <!-- Todo 列表 -->
    <ul class="todo-list">
      <li class="todo-item">
        <span class="checkbox"></span>
        <span class="todo-text">完成项目报告文档</span>
        <span class="todo-date">今天</span>
      </li>

      <li class="todo-item completed">
        <span class="checkbox checked">✓</span>
        <span class="todo-text">购买生活用品</span>
        <span class="todo-date">昨天</span>
      </li>

      <li class="todo-item">
        <span class="checkbox"></span>
        <span class="todo-text">回复客户邮件</span>
        <span class="todo-date">今天</span>
      </li>

      <li class="todo-item">
        <span class="checkbox"></span>
        <span class="todo-text">准备周五的会议材料</span>
        <span class="todo-date">本周内</span>
      </li>

      <li class="todo-item completed">
        <span class="checkbox checked">✓</span>
        <span class="todo-text">晨跑 30 分钟</span>
        <span class="todo-date">今天</span>
      </li>

      <li class="todo-item">
        <span class="checkbox"></span>
        <span class="todo-text">学习 Vue 3 新特性</span>
        <span class="todo-date">本周内</span>
      </li>
    </ul>

    <!-- 底部状态栏 -->
    <footer class="footer">
      <span class="count">共 6 项，已完成 2 项</span>
      <button class="clear-btn" disabled>清除已完成</button>
    </footer>
  </div>
</template>

<style scoped>
/* ========== TodoList 静态页面样式 ========== */

:root {
  --primary: #4f46e5;
  --primary-light: #6366f1;
  --primary-bg: #eef2ff;
  --text: #1f2937;
  --text-secondary: #6b7280;
  --text-muted: #9ca3af;
  --bg: #f9fafb;
  --card-bg: #ffffff;
  --border: #e5e7eb;
  --border-light: #f3f4f6;
  --success: #10b981;
  --success-bg: #d1fae5;
  --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.07), 0 2px 4px -2px rgba(0, 0, 0, 0.05);
  --shadow-lg: 0 10px 25px -5px rgba(0, 0, 0, 0.08), 0 8px 10px -6px rgba(0, 0, 0, 0.04);

  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC',
    'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
  font-size: 15px;
  line-height: 1.5;
  color: var(--text);
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

@media (prefers-color-scheme: dark) {
  :root {
    --primary: #818cf8;
    --primary-light: #a5b4fc;
    --primary-bg: rgba(129, 140, 248, 0.15);
    --text: #f3f4f6;
    --text-secondary: #9ca3af;
    --text-muted: #6b7280;
    --bg: #111827;
    --card-bg: #1f2937;
    --border: #374151;
    --border-light: #374151;
    --success: #34d399;
    --success-bg: rgba(52, 211, 153, 0.15);
    --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
    --shadow-lg: 0 10px 25px -5px rgba(0, 0, 0, 0.4);
  }
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(135deg, var(--bg) 0%, var(--primary-bg) 100%);
}

/* ========== 主容器 ========== */
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 48px 20px;
}

/* ========== 头部 ========== */
.header {
  text-align: center;
  margin-bottom: 32px;
}

.title {
  margin: 0 0 8px;
  font-size: 32px;
  font-weight: 700;
  color: var(--text);
  letter-spacing: -0.5px;
}

.subtitle {
  margin: 0;
  font-size: 15px;
  color: var(--text-secondary);
}

/* ========== 输入栏 ========== */
.input-bar {
  display: flex;
  gap: 10px;
  background: var(--card-bg);
  padding: 12px;
  border-radius: 12px;
  box-shadow: var(--shadow);
  margin-bottom: 20px;
  border: 1px solid var(--border);
}

.todo-input {
  flex: 1;
  padding: 10px 14px;
  font-size: 15px;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--bg);
  color: var(--text);
  outline: none;
}

.todo-input::placeholder {
  color: var(--text-muted);
}

.todo-input:disabled {
  opacity: 0.8;
}

.add-btn {
  padding: 10px 22px;
  font-size: 15px;
  font-weight: 600;
  color: #fff;
  background: var(--primary);
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s;
}

.add-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* ========== 筛选标签 ========== */
.filters {
  display: flex;
  gap: 6px;
  margin-bottom: 16px;
}

.filter {
  padding: 6px 16px;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
  background: transparent;
  border: 1px solid transparent;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.2s;
}

.filter.active {
  color: var(--primary);
  background: var(--primary-bg);
  border-color: var(--primary);
}

/* ========== Todo 列表 ========== */
.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
  background: var(--card-bg);
  border-radius: 12px;
  box-shadow: var(--shadow-lg);
  overflow: hidden;
  border: 1px solid var(--border);
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-light);
}

.todo-item:last-child {
  border-bottom: none;
}

/* 复选框 */
.checkbox {
  width: 22px;
  height: 22px;
  flex-shrink: 0;
  border: 2px solid var(--border);
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  color: #fff;
  font-weight: bold;
  transition: all 0.2s;
}

.checkbox.checked {
  background: var(--success);
  border-color: var(--success);
}

/* 任务文本 */
.todo-text {
  flex: 1;
  font-size: 15px;
  color: var(--text);
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: var(--text-muted);
}

/* 日期标签 */
.todo-date {
  font-size: 12px;
  padding: 3px 10px;
  color: var(--text-secondary);
  background: var(--border-light);
  border-radius: 12px;
  flex-shrink: 0;
}

/* ========== 底部 ========== */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 16px;
  padding: 12px 4px;
}

.count {
  font-size: 13px;
  color: var(--text-secondary);
}

.clear-btn {
  padding: 6px 14px;
  font-size: 13px;
  color: var(--text-secondary);
  background: transparent;
  border: 1px solid var(--border);
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
}

.clear-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* ========== 响应式 ========== */
@media (max-width: 480px) {
  .app {
    padding: 24px 16px;
  }

  .title {
    font-size: 26px;
  }

  .todo-item {
    padding: 14px 16px;
    gap: 10px;
  }

  .todo-date {
    display: none;
  }
}
</style>
