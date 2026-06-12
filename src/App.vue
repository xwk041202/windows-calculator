<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const history = ref([])
const historyCollapsed = ref(true)
const currentInput = ref('0')
const storedValue = ref(null)
const pendingOperator = ref(null)
const waitingForNewInput = ref(false)
const lastOperator = ref(null)
const lastOperand = ref(null)
const expressionText = ref('')
const hasError = ref(false)

const operatorSymbols = {
  add: '+',
  sub: '-',
  mul: '×',
  div: '÷',
}

const displayValue = computed(() => currentInput.value)
const expressionLine = computed(() => expressionText.value)

const memoryButtons = ['M+', 'M-', 'MR', 'MC', 'MS', 'M▼']

function normalizeNumber(value) {
  const rounded = Number.parseFloat(value.toPrecision(12))
  if (Object.is(rounded, -0)) {
    return 0
  }
  return rounded
}

function formatNumber(value) {
  if (!Number.isFinite(value)) {
    return '错误'
  }
  const normalized = normalizeNumber(value)
  return normalized.toString()
}

function parseDisplay() {
  const parsed = Number(currentInput.value)
  return Number.isNaN(parsed) ? 0 : parsed
}

function setError(message) {
  hasError.value = true
  currentInput.value = message
  expressionText.value = ''
}

function clearAll() {
  currentInput.value = '0'
  storedValue.value = null
  pendingOperator.value = null
  waitingForNewInput.value = false
  lastOperator.value = null
  lastOperand.value = null
  expressionText.value = ''
  hasError.value = false
}

function clearEntry() {
  if (hasError.value) {
    clearAll()
    return
  }
  currentInput.value = '0'
}

function backspace() {
  if (hasError.value) {
    clearAll()
    return
  }
  if (waitingForNewInput.value) {
    currentInput.value = '0'
    return
  }
  if (currentInput.value.length <= 1 || (currentInput.value.length === 2 && currentInput.value.startsWith('-'))) {
    currentInput.value = '0'
    return
  }
  currentInput.value = currentInput.value.slice(0, -1)
}

function appendDigit(digit) {
  if (hasError.value) {
    clearAll()
  }
  if (waitingForNewInput.value) {
    currentInput.value = digit
    waitingForNewInput.value = false
    return
  }
  if (currentInput.value === '0') {
    currentInput.value = digit
    return
  }
  currentInput.value += digit
}

function appendDecimal() {
  if (hasError.value) {
    clearAll()
  }
  if (waitingForNewInput.value) {
    currentInput.value = '0.'
    waitingForNewInput.value = false
    return
  }
  if (!currentInput.value.includes('.')) {
    currentInput.value += '.'
  }
}

function toggleSign() {
  if (hasError.value) {
    return
  }
  if (currentInput.value === '0') {
    return
  }
  if (currentInput.value.startsWith('-')) {
    currentInput.value = currentInput.value.slice(1)
  } else {
    currentInput.value = `-${currentInput.value}`
  }
}

function executeBinary(op, left, right) {
  if (op === 'add') {
    return left + right
  }
  if (op === 'sub') {
    return left - right
  }
  if (op === 'mul') {
    return left * right
  }
  if (op === 'div') {
    if (right === 0) {
      setError('无法除以零')
      return null
    }
    return left / right
  }
  return right
}

function updatePendingExpression() {
  if (storedValue.value === null || !pendingOperator.value) {
    expressionText.value = ''
    return
  }
  const symbol = operatorSymbols[pendingOperator.value]
  expressionText.value = `${formatNumber(storedValue.value)} ${symbol}`
}

function commitOperator(op) {
  if (hasError.value) {
    return
  }
  const currentValue = parseDisplay()

  if (storedValue.value === null) {
    storedValue.value = currentValue
  } else if (pendingOperator.value && !waitingForNewInput.value) {
    const result = executeBinary(pendingOperator.value, storedValue.value, currentValue)
    if (result === null) {
      return
    }
    storedValue.value = normalizeNumber(result)
    currentInput.value = formatNumber(storedValue.value)
  }

  pendingOperator.value = op
  waitingForNewInput.value = true
  lastOperator.value = null
  lastOperand.value = null
  updatePendingExpression()
}

function pushHistory(expression, result) {
  history.value.unshift({
    id: `${Date.now()}-${Math.random().toString(16).slice(2)}`,
    expression,
    result,
  })
  if (history.value.length > 50) {
    history.value = history.value.slice(0, 50)
  }
}

function equals() {
  if (hasError.value) {
    return
  }
  const currentValue = parseDisplay()

  if (pendingOperator.value && storedValue.value !== null) {
    const right = waitingForNewInput.value ? storedValue.value : currentValue
    const left = storedValue.value
    const result = executeBinary(pendingOperator.value, left, right)
    if (result === null) {
      return
    }
    const normalized = normalizeNumber(result)
    const expression = `${formatNumber(left)} ${operatorSymbols[pendingOperator.value]} ${formatNumber(right)} =`
    currentInput.value = formatNumber(normalized)
    expressionText.value = expression
    storedValue.value = normalized
    lastOperator.value = pendingOperator.value
    lastOperand.value = right
    pendingOperator.value = null
    waitingForNewInput.value = true
    pushHistory(expression, currentInput.value)
    return
  }

  if (lastOperator.value) {
    const left = currentValue
    const right = lastOperand.value ?? currentValue
    const result = executeBinary(lastOperator.value, left, right)
    if (result === null) {
      return
    }
    const normalized = normalizeNumber(result)
    const expression = `${formatNumber(left)} ${operatorSymbols[lastOperator.value]} ${formatNumber(right)} =`
    currentInput.value = formatNumber(normalized)
    expressionText.value = expression
    storedValue.value = normalized
    waitingForNewInput.value = true
    pushHistory(expression, currentInput.value)
  }
}

function applyUnary(type) {
  if (hasError.value) {
    return
  }
  const value = parseDisplay()
  let result = value
  let expression = ''

  if (type === 'percent') {
    if (pendingOperator.value && storedValue.value !== null) {
      result = (storedValue.value * value) / 100
    } else {
      result = value / 100
    }
    expression = `${formatNumber(value)}%`
  }

  if (type === 'reciprocal') {
    if (value === 0) {
      setError('无法除以零')
      return
    }
    result = 1 / value
    expression = `1/(${formatNumber(value)})`
  }

  if (type === 'square') {
    result = value * value
    expression = `sqr(${formatNumber(value)})`
  }

  if (type === 'sqrt') {
    if (value < 0) {
      setError('无效输入')
      return
    }
    result = Math.sqrt(value)
    expression = `sqrt(${formatNumber(value)})`
  }

  const normalized = normalizeNumber(result)
  currentInput.value = formatNumber(normalized)
  waitingForNewInput.value = true
  expressionText.value = expression
  if (!pendingOperator.value) {
    storedValue.value = normalized
  }
  pushHistory(expression, currentInput.value)
}

function useHistory(item) {
  currentInput.value = item.result
  storedValue.value = Number(item.result)
  pendingOperator.value = null
  waitingForNewInput.value = true
  lastOperator.value = null
  lastOperand.value = null
  expressionText.value = item.expression
  hasError.value = false
}

function handleAction(action) {
  if (action.startsWith('digit:')) {
    appendDigit(action.split(':')[1])
    return
  }

  if (action === 'decimal') {
    appendDecimal()
    return
  }

  if (action === 'sign') {
    toggleSign()
    return
  }

  if (action === 'backspace') {
    backspace()
    return
  }

  if (action === 'ce') {
    clearEntry()
    return
  }

  if (action === 'c') {
    clearAll()
    return
  }

  if (action === 'equals') {
    equals()
    return
  }

  if (action === 'add' || action === 'sub' || action === 'mul' || action === 'div') {
    commitOperator(action)
    return
  }

  if (action === 'percent' || action === 'reciprocal' || action === 'square' || action === 'sqrt') {
    applyUnary(action)
  }
}

function onKeydown(event) {
  const { key } = event

  if (/^[0-9]$/.test(key)) {
    event.preventDefault()
    handleAction(`digit:${key}`)
    return
  }

  const keyActionMap = {
    '.': 'decimal',
    ',': 'decimal',
    '+': 'add',
    '-': 'sub',
    '*': 'mul',
    '/': 'div',
    Enter: 'equals',
    '=': 'equals',
    Backspace: 'backspace',
    Escape: 'c',
    '%': 'percent',
    F9: 'sign',
  }

  const mapped = keyActionMap[key]
  if (mapped) {
    event.preventDefault()
    handleAction(mapped)
  }
}

onMounted(() => {
  window.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <div class="calculator-page">
    <aside class="history-panel">
      <header
        class="history-header"
        :class="{ collapsed: historyCollapsed }"
        @click="historyCollapsed = !historyCollapsed"
      >
        <span class="history-header-text">历史记录</span>
        <span class="history-toggle">{{ historyCollapsed ? '▼' : '▲' }}</span>
      </header>
      <div v-if="!historyCollapsed" class="history-content">
        <p v-if="history.length === 0" class="history-empty">暂无历史</p>
        <button
          v-for="item in history"
          :key="item.id"
          class="history-item"
          @click="useHistory(item)"
        >
          <span class="history-expression">{{ item.expression }}</span>
          <span class="history-result">{{ item.result }}</span>
        </button>
      </div>
    </aside>

    <main class="calculator-shell">
      <header class="top-bar">
        <h1 class="title">标准</h1>
        <span class="mode-hint">Windows10 风格计算器</span>
      </header>

      <section class="display-panel">
        <div class="expression-line">{{ expressionLine }}</div>
        <div class="result-line">{{ displayValue }}</div>
      </section>

      <section class="keypad-panel">
        <div class="row row-memory">
          <button
            v-for="label in memoryButtons"
            :key="label"
            type="button"
            class="memory-button"
            disabled
          >
            {{ label }}
          </button>
        </div>

        <div class="row row-operations">
          <button type="button" @click="handleAction('percent')">%</button>
          <button type="button" @click="handleAction('ce')">CE</button>
          <button type="button" @click="handleAction('c')">C</button>
          <button type="button" @click="handleAction('backspace')">⌫</button>
        </div>

        <div class="row row-operations">
          <button type="button" @click="handleAction('reciprocal')">1/x</button>
          <button type="button" @click="handleAction('square')">x²</button>
          <button type="button" @click="handleAction('sqrt')">√x</button>
          <button type="button" @click="handleAction('div')">÷</button>
        </div>

        <div class="row row-number">
          <button type="button" @click="handleAction('digit:7')">7</button>
          <button type="button" @click="handleAction('digit:8')">8</button>
          <button type="button" @click="handleAction('digit:9')">9</button>
          <button type="button" @click="handleAction('mul')">×</button>
        </div>

        <div class="row row-number">
          <button type="button" @click="handleAction('digit:4')">4</button>
          <button type="button" @click="handleAction('digit:5')">5</button>
          <button type="button" @click="handleAction('digit:6')">6</button>
          <button type="button" @click="handleAction('sub')">-</button>
        </div>

        <div class="row row-number">
          <button type="button" @click="handleAction('digit:1')">1</button>
          <button type="button" @click="handleAction('digit:2')">2</button>
          <button type="button" @click="handleAction('digit:3')">3</button>
          <button type="button" @click="handleAction('add')">+</button>
        </div>

        <div class="row row-number">
          <button type="button" @click="handleAction('sign')">±</button>
          <button type="button" @click="handleAction('digit:0')">0</button>
          <button type="button" @click="handleAction('decimal')">.</button>
          <button type="button" @click="handleAction('equals')">=</button>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.calculator-page {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 240px 1fr;
  background: var(--win10-bg);
  color: var(--win10-text);
}

.history-panel {
  border-right: 1px solid var(--win10-border);
  padding: 12px;
  background: var(--win10-bg);
  overflow-y: auto;
}

.history-header {
  font-size: 13px;
  font-weight: 600;
  margin: 0 0 10px 0;
  color: var(--win10-text);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  padding: 4px 0;
  transition: color 0.2s ease;
  user-select: none;
  -webkit-user-select: none;
}

.history-header:hover {
  color: #666;
}

.history-header.collapsed {
  margin-bottom: 0;
}

.history-toggle {
  font-size: 11px;
  display: inline-flex;
  transition: transform 0.2s ease;
}

.history-content {
  min-height: 100px;
  max-height: 400px;
  display: grid;
  gap: 6px;
  align-content: start;
  overflow-y: auto;
  padding: 10px 0;
  animation: slideDown 0.2s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    max-height: 0;
  }
  to {
    opacity: 1;
    max-height: 400px;
  }
}

.history-empty {
  color: var(--win10-text-light);
  font-size: 12px;
  text-align: center;
  padding: 20px 0;
}

.history-item {
  display: grid;
  gap: 2px;
  text-align: right;
  border: 1px solid var(--win10-border);
  background: var(--win10-result-bg);
  padding: 8px;
  cursor: pointer;
  border-radius: 2px;
  transition: all 0.15s ease;
}

.history-item:hover {
  border-color: #888;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.history-item:active {
  border-color: #666;
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.1);
}

.history-expression {
  color: var(--win10-text-light);
  font-size: 11px;
  font-family: 'Consolas', monospace;
}

.history-result {
  font-size: 16px;
  font-weight: 500;
  color: var(--win10-text);
}

.calculator-shell {
  padding: 20px;
  display: grid;
  grid-template-rows: auto auto 1fr;
  gap: 16px;
  max-width: 500px;
}

.top-bar {
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.title {
  margin: 0;
  font-size: 26px;
  font-weight: 400;
  letter-spacing: -0.5px;
}

.mode-hint {
  color: var(--win10-text-light);
  font-size: 12px;
  opacity: 0.8;
}

.display-panel {
  border: 1px solid var(--win10-border);
  border-radius: 2px;
  padding: 14px;
  display: grid;
  gap: 4px;
  background: var(--win10-result-bg);
}

.expression-line {
  text-align: right;
  color: var(--win10-text-light);
  min-height: 18px;
  font-size: 13px;
  font-family: 'Segoe UI', sans-serif;
  letter-spacing: 0.3px;
}

.result-line {
  text-align: right;
  font-size: 44px;
  min-height: 52px;
  font-weight: 300;
  font-variant-numeric: tabular-nums;
  line-height: 1;
  word-break: break-all;
  color: var(--win10-text);
}

.keypad-panel {
  display: grid;
  gap: 8px;
}

.row {
  display: grid;
  gap: 8px;
}

.row-memory {
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 6px !important;
}

.row-operations,
.row-number {
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 6px !important;
}

button {
  height: 48px;
  border: 1px solid var(--win10-border);
  background: var(--win10-button-bg);
  color: var(--win10-text);
  cursor: pointer;
  font-size: 15px;
  font-weight: 500;
  border-radius: 2px;
  transition: all 0.15s ease;
  user-select: none;
  -webkit-user-select: none;
}

button:hover:not(:disabled) {
  background: var(--win10-button-hover);
  border-color: #888;
}

button:active:not(:disabled) {
  background: var(--win10-button-active);
  border-color: #666;
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.1);
}

button:disabled {
  background: var(--win10-button-disabled);
  color: #aaa;
  cursor: not-allowed;
  opacity: 0.7;
}

.memory-button {
  background: #f5f5f5;
  font-size: 12px;
}

.memory-button:disabled {
  background: #e8e8e8;
  color: #999;
}

.row-operations button:nth-child(1) {
  background: var(--win10-operator-bg);
}

.row-operations button:nth-child(1):hover:not(:disabled) {
  background: var(--win10-operator-hover);
}

.row-operations button:nth-child(1):active:not(:disabled) {
  background: #e0e0e0;
}

.row-operations button:nth-child(2),
.row-operations button:nth-child(3),
.row-operations button:nth-child(4) {
  background: #fff;
}

.row-operations button:nth-child(2):hover:not(:disabled),
.row-operations button:nth-child(3):hover:not(:disabled),
.row-operations button:nth-child(4):hover:not(:disabled) {
  background: #f5f5f5;
}

.row-operations button:nth-child(2):active:not(:disabled),
.row-operations button:nth-child(3):active:not(:disabled),
.row-operations button:nth-child(4):active:not(:disabled) {
  background: #e8e8e8;
}

@media (max-width: 900px) {
  .calculator-page {
    grid-template-columns: 1fr;
  }

  .history-panel {
    border-right: 0;
    border-bottom: 1px solid var(--win10-border);
    max-height: 200px;
  }

  .calculator-shell {
    max-width: none;
  }

  .result-line {
    font-size: 36px;
    min-height: 42px;
  }

  button {
    height: 42px;
    font-size: 14px;
  }
}

@media (max-width: 600px) {
  .calculator-shell {
    padding: 12px;
    gap: 12px;
  }

  .title {
    font-size: 20px;
  }

  .mode-hint {
    font-size: 11px;
  }

  button {
    height: 40px;
    font-size: 13px;
  }

  .result-line {
    font-size: 28px;
    min-height: 32px;
  }
}
</style>

<style>
:root {
  --win10-bg: #f0f0f0;
  --win10-border: #d0d0d0;
  --win10-text: #000;
  --win10-text-light: #7f7f7f;
  --win10-button-bg: #e8e8e8;
  --win10-button-hover: #ddd;
  --win10-button-active: #c0c0c0;
  --win10-button-disabled: #e0e0e0;
  --win10-operator-bg: #fff;
  --win10-operator-hover: #f5f5f5;
  --win10-result-bg: #fff;
}

@media (prefers-color-scheme: dark) {
  :root {
    --win10-bg: #2d2d2d;
    --win10-border: #404040;
    --win10-text: #e0e0e0;
    --win10-text-light: #909090;
    --win10-button-bg: #3a3a3a;
    --win10-button-hover: #4a4a4a;
    --win10-button-active: #505050;
    --win10-button-disabled: #333;
    --win10-operator-bg: #333;
    --win10-operator-hover: #3a3a3a;
    --win10-result-bg: #1e1e1e;
  }
}
</style>
