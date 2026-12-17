<script setup>
import { ref, computed, onMounted, watch, nextTick } from 'vue'

const STORAGE_KEY = 'mubu-todo-items-v1'

const todos = ref([])
const newTodoText = ref('')
const dayTag = ref('123')
const activeFilter = ref('all')
const openMenuId = ref(null)
const editingId = ref(null)
const editText = ref('')
const editInput = ref(null)

const dayTags = ['今天', '明天', '本周']

const defaultTodos = [
  { id: 1, text: '整理本周产品需求文档', category: '工作', priority: 'high', time: '09:30', done: false, tag: '今天' },
  { id: 2, text: '和设计同学确认新版首页视觉稿', category: '协作', priority: 'high', time: '11:00', done: false, tag: '今天' },
  { id: 3, text: '阅读《原子习惯》第三章', category: '学习', priority: 'medium', time: '14:00', done: false, tag: '今天' },
  { id: 4, text: '去超市采购一周的食材', category: '其他', priority: '', time: '18:30', done: false, tag: '今天' },
  { id: 5, text: '回复客户的项目咨询邮件', category: '工作', priority: 'medium', time: '10:20', done: false, tag: '今天' },
  { id: 6, text: '健身有氧训练 40 分钟', category: '其他', priority: '', time: '20:00', done: false, tag: '今天' },
  { id: 7, text: '梳理下周会议议程', category: '协作', priority: '', time: '16:00', done: false, tag: '今天' },
  { id: 8, text: '晨间阅读与复盘', category: '学习', priority: '', time: '08:00', done: true, tag: '今天' },
  { id: 9, text: '完成每日站会汇报', category: '工作', priority: '', time: '09:00', done: true, tag: '今天' },
]

const dateLabel = computed(() => {
  const now = new Date()
  const week = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'][now.getDay()]
  return `${now.getFullYear()} 年 ${now.getMonth() + 1} 月 ${now.getDate()} 日 · ${week} · 保持专注`
})

const total = computed(() => todos.value.length)
const doneCount = computed(() => todos.value.filter(t => t.done).length)
const doingCount = computed(() => total.value - doneCount.value)
const progress = computed(() => (total.value === 0 ? 0 : Math.round((doneCount.value / total.value) * 100)))
const todayCount = computed(() => todos.value.filter(t => t.tag === '今天' && !t.done).length)

const filteredTodos = computed(() => {
  if (activeFilter.value === 'doing') return todos.value.filter(t => !t.done)
  if (activeFilter.value === 'done') return todos.value.filter(t => t.done)
  return todos.value
})

const filters = computed(() => [
  { key: 'all', label: '全部', count: total.value },
  { key: 'doing', label: '进行中', count: doingCount.value },
  { key: 'done', label: '已完成', count: doneCount.value },
])

const ringR = 26
const ringLen = 2 * Math.PI * ringR
const ringOffset = computed(() => ringLen * (1 - progress.value / 100))

function nowTime() {
  const d = new Date()
  return `${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`
}

function addTodo() {
  const text = newTodoText.value.trim()
  if (!text) return
  todos.value.unshift({
    id: Date.now(),
    text,
    category: '其他',
    priority: '',
    time: nowTime(),
    done: false,
    tag: dayTag.value,
  })
  newTodoText.value = ''
  activeFilter.value = 'all'
}

function cycleDayTag() {
  const i = dayTags.indexOf(dayTag.value)
  dayTag.value = dayTags[(i + 1) % dayTags.length]
}

function toggleDone(id) {
  const t = todos.value.find(x => x.id === id)
  if (t) t.done = !t.done
}

function removeTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id)
  openMenuId.value = null
}

function setPriority(id, priority) {
  const t = todos.value.find(x => x.id === id)
  if (t) t.priority = t.priority === priority ? '' : priority
  openMenuId.value = null
}

function cycleCategory(id) {
  const cats = ['其他', '工作', '学习', '协作']
  const t = todos.value.find(x => x.id === id)
  if (t) t.category = cats[(cats.indexOf(t.category) + 1) % cats.length]
  openMenuId.value = null
}

function toggleMenu(id) {
  openMenuId.value = openMenuId.value === id ? null : id
}

function startEdit(t) {
  editingId.value = t.id
  editText.value = t.text
  openMenuId.value = null
  nextTick(() => editInput.value && editInput.value.focus())
}

function saveEdit(id) {
  const t = todos.value.find(x => x.id === id)
  if (t && editText.value.trim()) t.text = editText.value.trim()
  editingId.value = null
}

function cancelEdit() {
  editingId.value = null
}

function clearDone() {
  todos.value = todos.value.filter(t => !t.done)
}

function handleOutside(e) {
  if (!e.target.closest('.item-menu-wrap')) openMenuId.value = null
}

onMounted(() => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    todos.value = saved ? JSON.parse(saved) : defaultTodos.map(t => ({ ...t }))
  } catch (e) {
    todos.value = defaultTodos.map(t => ({ ...t }))
  }
  document.addEventListener('click', handleOutside)
})

watch(todos, val => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(val))
}, { deep: true })
</script>

<template>
  <div class="page">
    <div class="container">
      <header class="header">
        <div class="head-left">
          <div class="eyebrow">TODO LIST</div>
          <h1>今天要做的事</h1>
          <p class="subtitle">{{ dateLabel }}</p>
        </div>
        <div class="progress-card">
          <div class="ring">
            <svg viewBox="0 0 64 64">
              <circle class="ring-track" cx="32" cy="32" :r="ringR" />
              <circle class="ring-fill" cx="32" cy="32" :r="ringR" :stroke-dasharray="ringLen" :stroke-dashoffset="ringOffset" />
            </svg>
            <span class="ring-label">{{ progress }}<small>%</small></span>
          </div>
          <div class="progress-text">
            <span class="progress-title">今日进度</span>
            <span class="progress-desc">已完成 {{ doneCount }} / {{ total }} 项</span>
          </div>
        </div>
      </header>

      <main class="card">
        <div class="input-bar">
          <span class="plus">+</span>
          <input v-model="newTodoText" class="todo-input" type="text" placeholder="添加新的待办事项..." @keyup.enter="addTodo" />
          <button class="day-tag" @click="cycleDayTag" title="点击切换：今天 / 明天 / 本周">{{ dayTag }}</button>
          <button class="add-btn" @click="addTodo">添加</button>
        </div>

        <div class="filter-bar">
          <button v-for="f in filters" :key="f.key" class="filter" :class="{ active: activeFilter === f.key }" @click="activeFilter = f.key">
            {{ f.label }} <span class="filter-count">{{ f.count }}</span>
          </button>
        </div>

        <div class="divider"></div>

        <div class="section-head">
          <span class="section-title">{{ activeFilter === 'all' ? '今日待办' : activeFilter === 'doing' ? '进行中' : '已完成' }}</span>
          <span class="section-count">{{ filteredTodos.length }} 项</span>
        </div>

        <ul class="todo-list">
          <li v-for="t in filteredTodos" :key="t.id" class="todo-item" :class="{ completed: t.done }">
            <button class="checkbox" :class="{ checked: t.done }" @click="toggleDone(t.id)" aria-label="切换完成">
              <svg v-if="t.done" viewBox="0 0 16 16"><path d="M3 8l3.2 3.2L13 4.5" /></svg>
            </button>

            <div class="todo-main">
              <input v-if="editingId === t.id" ref="editInput" v-model="editText" class="edit-input" @keyup.enter="saveEdit(t.id)" @keyup.esc="cancelEdit" @blur="saveEdit(t.id)" />
              <div v-else class="todo-text" @dblclick="startEdit(t)" title="双击编辑">{{ t.text }}</div>
              <div class="meta">
                <span class="cat-tag" :class="'cat-' + t.category">{{ t.category }}</span>
                <span v-if="t.priority" class="pri-tag" :class="'pri-' + t.priority">{{ t.priority === 'high' ? '高优先级' : '中优先级' }}</span>
                <span class="time"><svg viewBox="0 0 16 16"><circle cx="8" cy="8" r="6"/><path d="M8 4.5V8l2.5 1.5"/></svg>{{ t.time }}</span>
              </div>
            </div>

            <div class="item-menu-wrap">
              <button class="more" @click.stop="toggleMenu(t.id)" aria-label="更多操作">···</button>
              <div v-if="openMenuId === t.id" class="item-menu" @click.stop>
                <button @click="startEdit(t)">编辑内容</button>
                <button @click="setPriority(t.id, 'high')">高优先级</button>
                <button @click="setPriority(t.id, 'medium')">中优先级</button>
                <button @click="cycleCategory(t.id)">切换分类（{{ t.category }}）</button>
                <button class="danger" @click="removeTodo(t.id)">删除</button>
              </div>
            </div>
          </li>
          <li v-if="filteredTodos.length === 0" class="empty">这里空空的，添加一个待办吧 ✨</li>
        </ul>
      </main>

      <footer class="footer">
        <span>共 {{ total }} 项 · 已完成 {{ doneCount }} 项 · 进行中 {{ todayCount }} 项</span>
        <button class="clear-btn" @click="clearDone" :disabled="doneCount === 0">清除已完成</button>
      </footer>
    </div>
  </div>
</template>
