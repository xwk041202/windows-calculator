<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const activeMode = ref('standard')

const history = ref([])
const historyOpen = ref(false)
const currentInput = ref('0')
const storedValue = ref(null)
const pendingOperator = ref(null)
const waitingForNewInput = ref(false)
const lastOperator = ref(null)
const lastOperand = ref(null)
const expressionText = ref('')
const hasError = ref(false)
const unitCategory = ref('length')
const unitValue = ref('1')
const unitFrom = ref('kilometer')
const unitTo = ref('mile')
const programmerValue = ref('0')
const programmerBase = ref('dec')
const programmerPendingOperator = ref(null)
const programmerStoredValue = ref(null)
const programmerSecondValue = ref('0')
const programmerShiftAmount = ref('1')

const operatorSymbols = {
  add: '+',
  sub: '-',
  mul: '×',
  div: '÷',
}

const modeOptions = [
  { value: 'standard', label: '标准' },
  { value: 'unit', label: '单位换算' },
  { value: 'programmer', label: '程序员' },
]

const modeLabels = {
  standard: '标准',
  unit: '单位换算',
  programmer: '程序员',
}

const programmerBaseOptions = [
  { value: 'bin', label: 'BIN', radix: 2 },
  { value: 'oct', label: 'OCT', radix: 8 },
  { value: 'dec', label: 'DEC', radix: 10 },
  { value: 'hex', label: 'HEX', radix: 16 },
]

const programmerOperations = [
  { value: 'and', label: 'AND' },
  { value: 'or', label: 'OR' },
  { value: 'xor', label: 'XOR' },
  { value: 'not', label: 'NOT' },
  { value: 'lshift', label: '<<' },
  { value: 'rshift', label: '>>' },
]

const programmerDigitRows = [
  ['0', '1', '2', '3'],
  ['4', '5', '6', '7'],
  ['8', '9', 'A', 'B'],
  ['C', 'D', 'E', 'F'],
]

const unitCategories = {
  length: {
    label: '长度',
    units: {
      millimeter: { label: '毫米', factor: 0.001 },
      centimeter: { label: '厘米', factor: 0.01 },
      meter: { label: '米', factor: 1 },
      kilometer: { label: '千米', factor: 1000 },
      inch: { label: '英寸', factor: 0.0254 },
      foot: { label: '英尺', factor: 0.3048 },
      yard: { label: '码', factor: 0.9144 },
      mile: { label: '英里', factor: 1609.344 },
    },
  },
  mass: {
    label: '质量',
    units: {
      gram: { label: '克', factor: 1 },
      kilogram: { label: '千克', factor: 1000 },
      ounce: { label: '盎司', factor: 28.349523125 },
      pound: { label: '磅', factor: 453.59237 },
    },
  },
  temperature: {
    label: '温度',
    units: {
      celsius: { label: '摄氏度' },
      fahrenheit: { label: '华氏度' },
      kelvin: { label: '开尔文' },
    },
  },
}

const unitCategoryOptions = computed(() =>
  Object.entries(unitCategories).map(([value, category]) => ({ value, label: category.label })),
)

const unitOptions = computed(() => {
  const category = unitCategories[unitCategory.value]
  return Object.entries(category.units).map(([value, unit]) => ({ value, label: unit.label }))
})

const displayValue = computed(() => currentInput.value)
const expressionLine = computed(() => expressionText.value)
const activeModeLabel = computed(() => modeLabels[activeMode.value])
const activeModeOptionLabel = computed(
  () => modeOptions.find((option) => option.value === activeMode.value)?.label ?? '标准',
)

const unitResult = computed(() => {
  const value = Number.parseFloat(unitValue.value)
  if (Number.isNaN(value)) {
    return '无效输入'
  }

  const category = unitCategories[unitCategory.value]
  const fromUnit = category.units[unitFrom.value]
  const toUnit = category.units[unitTo.value]

  if (!fromUnit || !toUnit) {
    return '无效单位'
  }

  if (unitCategory.value === 'temperature') {
    const celsius = convertTemperature(value, unitFrom.value)
    const result = convertTemperatureFromCelsius(celsius, unitTo.value)
    return formatUnitNumber(result)
  }

  const baseValue = value * fromUnit.factor
  const result = baseValue / toUnit.factor
  return formatUnitNumber(result)
})

const programmerCurrentValue = computed(() => parseProgrammerValue(programmerValue.value))
const programmerSecondParsedValue = computed(() => parseProgrammerValue(programmerSecondValue.value))

const programmerFormattedValues = computed(() => {
  const value = programmerCurrentValue.value
  return {
    bin: formatProgrammerValue(value, 2),
    oct: formatProgrammerValue(value, 8),
    dec: formatProgrammerValue(value, 10),
    hex: formatProgrammerValue(value, 16),
  }
})

const programmerExpression = computed(() => {
  if (!programmerPendingOperator.value) {
    return ''
  }
  const operatorLabel = programmerOperations.find((item) => item.value === programmerPendingOperator.value)?.label ?? ''
  const left = formatProgrammerValue(programmerStoredValue.value ?? 0, getProgrammerRadix())
  const right = formatProgrammerValue(programmerSecondParsedValue.value, getProgrammerRadix())
  if (programmerPendingOperator.value === 'not') {
    return `${operatorLabel} ${left}`
  }
  return `${left} ${operatorLabel} ${right}`
})

const programmerResult = computed(() => formatProgrammerValue(programmerCurrentValue.value, getProgrammerRadix()))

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

function formatUnitNumber(value) {
  if (!Number.isFinite(value)) {
    return '无效输入'
  }
  const normalized = normalizeNumber(value)
  return normalized.toString()
}

function getProgrammerRadix() {
  return programmerBaseOptions.find((option) => option.value === programmerBase.value)?.radix ?? 10
}

function parseProgrammerValue(value) {
  const normalized = String(value).trim()
  if (normalized.length === 0 || normalized === '-') {
    return 0
  }

  const radix = getProgrammerRadix()
  const parsed = Number.parseInt(normalized, radix)
  return Number.isNaN(parsed) ? 0 : parsed | 0
}

function formatProgrammerValue(value, radix) {
  const normalized = Number(value) | 0
  if (radix === 2) {
    return (normalized >>> 0).toString(2)
  }
  if (radix === 8) {
    return (normalized >>> 0).toString(8)
  }
  if (radix === 16) {
    return (normalized >>> 0).toString(16).toUpperCase()
  }
  return normalized.toString(10)
}

function formatProgrammerAllBases(value) {
  const normalized = Number(value) | 0
  return {
    bin: (normalized >>> 0).toString(2),
    oct: (normalized >>> 0).toString(8),
    dec: normalized.toString(10),
    hex: (normalized >>> 0).toString(16).toUpperCase(),
  }
}

function syncProgrammerInputFromValue(value) {
  const radix = getProgrammerRadix()
  programmerValue.value = formatProgrammerValue(value, radix)
}

function applyProgrammerResult(value) {
  const normalized = Number(value) | 0
  programmerStoredValue.value = normalized
  syncProgrammerInputFromValue(normalized)
}

function handleProgrammerOperation(operation) {
  const currentValue = programmerCurrentValue.value

  if (operation === 'not') {
    applyProgrammerResult(~currentValue)
    programmerPendingOperator.value = null
    return
  }

  if (operation === 'lshift' || operation === 'rshift') {
    const shiftAmount = Math.max(0, Number.parseInt(programmerShiftAmount.value, 10) || 0) & 31
    const result = operation === 'lshift' ? currentValue << shiftAmount : currentValue >> shiftAmount
    applyProgrammerResult(result)
    programmerPendingOperator.value = null
    return
  }

  if (programmerPendingOperator.value && programmerStoredValue.value !== null) {
    const left = programmerStoredValue.value | 0
    const right = currentValue | 0
    let result = left
    if (programmerPendingOperator.value === 'and') {
      result = left & right
    } else if (programmerPendingOperator.value === 'or') {
      result = left | right
    } else if (programmerPendingOperator.value === 'xor') {
      result = left ^ right
    }
    applyProgrammerResult(result)
  }

  programmerStoredValue.value = programmerCurrentValue.value | 0
  programmerPendingOperator.value = operation
  programmerSecondValue.value = '0'
}

function finalizeProgrammerOperation() {
  if (!programmerPendingOperator.value || programmerStoredValue.value === null) {
    return
  }

  const left = programmerStoredValue.value | 0
  const right = programmerCurrentValue.value | 0
  let result = right

  if (programmerPendingOperator.value === 'and') {
    result = left & right
  } else if (programmerPendingOperator.value === 'or') {
    result = left | right
  } else if (programmerPendingOperator.value === 'xor') {
    result = left ^ right
  }

  applyProgrammerResult(result)
  programmerPendingOperator.value = null
  programmerStoredValue.value = null
}

function updateProgrammerInput(rawValue) {
  const radix = getProgrammerRadix()
  if (rawValue.trim().length === 0) {
    programmerValue.value = '0'
    return
  }

  const allowedPattern = radix === 16 ? /^[0-9a-fA-F]+$/ : radix === 10 ? /^-?[0-9]+$/ : radix === 8 ? /^[0-7]+$/ : /^[01]+$/
  const sanitized = radix === 10 ? rawValue.replace(/[^0-9-]/g, '') : rawValue.replace(/[^0-9a-fA-F]/g, '')

  if (!allowedPattern.test(sanitized)) {
    return
  }

  programmerValue.value = sanitized
}

function syncProgrammerMode() {
  syncProgrammerInputFromValue(programmerCurrentValue.value)
}

function convertTemperature(value, fromUnit) {
  if (fromUnit === 'celsius') {
    return value
  }
  if (fromUnit === 'fahrenheit') {
    return ((value - 32) * 5) / 9
  }
  return value - 273.15
}

function convertTemperatureFromCelsius(value, toUnit) {
  if (toUnit === 'celsius') {
    return value
  }
  if (toUnit === 'fahrenheit') {
    return (value * 9) / 5 + 32
  }
  return value + 273.15
}

function parseDisplay() {
  const parsed = Number(currentInput.value)
  return Number.isNaN(parsed) ? 0 : parsed
}

function setMode(mode) {
  activeMode.value = mode
  if (mode !== 'standard') {
    historyOpen.value = false
  }
  if (mode === 'programmer') {
    syncProgrammerMode()
  }
}

function toggleHistory() {
  historyOpen.value = !historyOpen.value
}

function swapUnits() {
  const previousFrom = unitFrom.value
  unitFrom.value = unitTo.value
  unitTo.value = previousFrom
}

watch(unitCategory, () => {
  const unitKeys = Object.keys(unitCategories[unitCategory.value].units)
  unitFrom.value = unitKeys[0]
  unitTo.value = unitKeys[1] ?? unitKeys[0]
})

watch(programmerBase, () => {
  syncProgrammerMode()
})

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
  if (activeMode.value === 'programmer') {
    if (action === 'equals') {
      finalizeProgrammerOperation()
      return
    }

    if (action.startsWith('digit:')) {
      const digit = action.split(':')[1]
      updateProgrammerInput(`${programmerValue.value === '0' ? '' : programmerValue.value}${digit}`)
      return
    }

    if (action === 'backspace') {
      programmerValue.value = programmerValue.value.length <= 1 ? '0' : programmerValue.value.slice(0, -1)
      return
    }

    if (action === 'c') {
      programmerValue.value = '0'
      programmerStoredValue.value = null
      programmerPendingOperator.value = null
      programmerSecondValue.value = '0'
      return
    }

    if (action === 'ce') {
      programmerValue.value = '0'
      return
    }

    if (action === 'sign') {
      programmerValue.value = programmerValue.value.startsWith('-') ? programmerValue.value.slice(1) : `-${programmerValue.value}`
      return
    }

    if (action === 'and' || action === 'or' || action === 'xor' || action === 'not' || action === 'lshift' || action === 'rshift') {
      if (action === 'not' || action === 'lshift' || action === 'rshift') {
        handleProgrammerOperation(action)
        return
      }
      handleProgrammerOperation(action)
      return
    }

    if (action === 'decimal') {
      return
    }

    return
  }

  if (activeMode.value !== 'standard') {
    return
  }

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
  if (activeMode.value !== 'standard') {
    return
  }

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
    <main class="calculator-shell">
      <header class="top-bar">
        <div>
          <h1 class="title">{{ activeModeLabel }}</h1>
          <span class="mode-hint">Windows10 风格计算器</span>
        </div>
        <div class="top-actions">
          <button
            v-if="activeMode === 'standard'"
            type="button"
            class="history-button"
            :class="{ active: historyOpen }"
            @click="toggleHistory"
          >
            <span class="history-button-icon">🕘</span>
          </button>

          <div class="mode-menu">
            <label class="mode-menu-label">
              <select v-model="activeMode" @change="setMode(activeMode)">
                <option v-for="option in modeOptions" :key="option.value" :value="option.value">
                  {{ option.label }}
                </option>
              </select>
            </label>
          </div>
        </div>
      </header>

      <div v-if="activeMode === 'standard' && historyOpen" class="history-popover">
        <header class="history-popover-header">
          <span>历史记录</span>
          <button type="button" class="history-close-button" @click="historyOpen = false">关闭</button>
        </header>
        <div class="history-content">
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
      </div>

      <section v-if="activeMode === 'standard'">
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
      </section>

      <section v-else-if="activeMode === 'unit'" class="unit-converter-panel">
        <div class="converter-card">
          <label class="converter-field">
            <span>类别</span>
            <select v-model="unitCategory">
              <option v-for="option in unitCategoryOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>

          <div class="converter-row">
            <label class="converter-field">
              <span>从</span>
              <select v-model="unitFrom">
                <option v-for="option in unitOptions" :key="option.value" :value="option.value">
                  {{ option.label }}
                </option>
              </select>
            </label>

            <button type="button" class="swap-button" @click="swapUnits">⇄</button>

            <label class="converter-field">
              <span>到</span>
              <select v-model="unitTo">
                <option v-for="option in unitOptions" :key="option.value" :value="option.value">
                  {{ option.label }}
                </option>
              </select>
            </label>
          </div>

          <label class="converter-field converter-input-field">
            <span>数值</span>
            <input v-model="unitValue" type="text" inputmode="decimal" placeholder="输入要换算的数值" />
          </label>

          <div class="converter-result">
            <span>结果</span>
            <strong>{{ unitResult }}</strong>
          </div>
        </div>
      </section>

      <section v-else-if="activeMode === 'programmer'" class="programmer-panel">
        <div class="programmer-card">
          <div class="programmer-display">
            <div class="programmer-expression">{{ programmerExpression }}</div>
            <div class="programmer-value">{{ programmerResult }}</div>
          </div>

          <div class="programmer-base-grid">
            <div v-for="item in programmerBaseOptions" :key="item.value" class="programmer-base-item">
              <span>{{ item.label }}</span>
              <strong>{{ programmerFormattedValues[item.value] }}</strong>
            </div>
          </div>

          <div class="programmer-controls">
            <label class="converter-field">
              <span>输入基数</span>
              <select v-model="programmerBase">
                <option v-for="option in programmerBaseOptions" :key="option.value" :value="option.value">
                  {{ option.label }}
                </option>
              </select>
            </label>

            <label class="converter-field converter-input-field">
              <span>数值</span>
              <input
                :value="programmerValue"
                type="text"
                inputmode="text"
                placeholder="输入整数"
                @input="updateProgrammerInput($event.target.value)"
              />
            </label>

            <label class="converter-field converter-input-field">
              <span>移位位数</span>
              <input v-model="programmerShiftAmount" type="text" inputmode="numeric" />
            </label>
          </div>

          <div class="programmer-keys">
            <button v-for="item in programmerOperations" :key="item.value" type="button" @click="handleAction(item.value)">
              {{ item.label }}
            </button>
          </div>

          <div class="programmer-digit-stack">
            <div v-for="row in programmerDigitRows" :key="row[0]" class="programmer-digit-row">
              <button v-for="digit in row" :key="digit" type="button" @click="handleAction(`digit:${digit}`)">
                {{ digit }}
              </button>
            </div>
          </div>

          <div class="programmer-keys programmer-actions">
            <button type="button" @click="handleAction('ce')">CE</button>
            <button type="button" @click="handleAction('c')">C</button>
            <button type="button" @click="handleAction('backspace')">⌫</button>
            <button type="button" @click="handleAction('equals')">=</button>
            <button type="button" @click="handleAction('sign')">±</button>
          </div>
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
  position: relative;
  overflow: visible;
}

.top-bar {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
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

.top-actions {
  display: flex;
  align-items: flex-end;
  gap: 10px;
  flex-wrap: nowrap;
  justify-content: flex-end;
}

.history-button {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 38px;
  padding: 0 12px;
  background: var(--win10-result-bg);
  white-space: nowrap;
}

.history-button.active {
  background: var(--win10-button-bg);
  border-color: #888;
}

.history-button-icon {
  font-size: 14px;
}

.mode-menu {
  min-width: 0;
}

.mode-menu-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: var(--win10-text-light);
  white-space: nowrap;
}

.mode-menu-label select {
  height: 38px;
  min-width: 170px;
  flex: 1;
  border: 1px solid var(--win10-border);
  border-radius: 2px;
  background: var(--win10-result-bg);
  color: var(--win10-text);
  padding: 0 10px;
  font: inherit;
}

.history-popover {
  position: absolute;
  top: 86px;
  right: 20px;
  z-index: 10;
  width: min(360px, calc(100vw - 280px));
  min-width: 260px;
  border: 1px solid var(--win10-border);
  border-radius: 4px;
  background: var(--win10-result-bg);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.18);
  padding: 12px;
  display: grid;
  gap: 10px;
}

.history-popover-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  font-size: 13px;
  font-weight: 600;
  color: var(--win10-text);
}

.history-close-button {
  height: 28px;
  padding: 0 10px;
  font-size: 12px;
  background: var(--win10-bg);
}

.history-content {
  min-height: 100px;
  max-height: 360px;
  display: grid;
  gap: 6px;
  align-content: start;
  overflow-y: auto;
  padding: 0;
  animation: slideDown 0.2s ease;
}

.programmer-panel {
  display: grid;
  gap: 16px;
}

.programmer-card {
  border: 1px solid var(--win10-border);
  border-radius: 2px;
  background: var(--win10-result-bg);
  padding: 16px;
  display: grid;
  gap: 14px;
  min-width: 0;
}

.programmer-display {
  display: grid;
  gap: 6px;
  padding: 14px;
  border: 1px solid var(--win10-border);
  background: var(--win10-bg);
  border-radius: 2px;
}

.programmer-expression {
  font-size: 12px;
  color: var(--win10-text-light);
  min-height: 16px;
}

.programmer-value {
  font-size: 30px;
  font-weight: 300;
  font-variant-numeric: tabular-nums;
  word-break: break-all;
}

.programmer-base-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(84px, 1fr));
  gap: 8px;
}

.programmer-base-item {
  display: grid;
  gap: 4px;
  border: 1px solid var(--win10-border);
  background: var(--win10-bg);
  padding: 10px;
  border-radius: 2px;
}

.programmer-base-item span {
  font-size: 11px;
  color: var(--win10-text-light);
}

.programmer-base-item strong {
  font-size: 16px;
  word-break: break-all;
}

.programmer-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 10px;
}

.programmer-digit-stack {
  display: flex;
  flex-direction: column-reverse;
  gap: 8px;
  min-width: 0;
}

.programmer-digit-row {
  display: grid;
  gap: 8px;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  min-width: 0;
}

.programmer-digit-row button,
.programmer-keys button {
  width: 100%;
  min-width: 0;
  height: 42px;
}

.programmer-keys {
  display: grid;
  gap: 8px;
  grid-template-columns: repeat(5, minmax(0, 1fr));
}

.unit-converter-panel {
  display: grid;
  gap: 16px;
}

.converter-card {
  border: 1px solid var(--win10-border);
  border-radius: 2px;
  background: var(--win10-result-bg);
  padding: 16px;
  display: grid;
  gap: 14px;
}

.converter-field {
  display: grid;
  gap: 6px;
  font-size: 12px;
  color: var(--win10-text-light);
  min-width: 0;
}

.converter-field select,
.converter-field input {
  height: 42px;
  border: 1px solid var(--win10-border);
  border-radius: 2px;
  background: var(--win10-bg);
  color: var(--win10-text);
  padding: 0 10px;
  font: inherit;
  width: 100%;
  min-width: 0;
  box-sizing: border-box;
}

.converter-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
  gap: 10px;
  align-items: end;
}

.swap-button {
  width: 42px;
  padding: 0;
  align-self: end;
}

.converter-input-field input {
  font-size: 20px;
}

.converter-result {
  display: grid;
  gap: 6px;
  padding: 14px;
  border: 1px solid var(--win10-border);
  border-radius: 2px;
  background: var(--win10-bg);
}

.converter-result span {
  font-size: 12px;
  color: var(--win10-text-light);
}

.converter-result strong {
  font-size: 28px;
  font-weight: 300;
  font-variant-numeric: tabular-nums;
  word-break: break-all;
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

  .top-bar {
    flex-direction: column;
  }

  .top-actions {
    width: 100%;
    flex-wrap: wrap;
    justify-content: space-between;
  }

  .mode-menu {
    width: 100%;
  }

  .mode-menu-label select {
    width: 100%;
    min-width: 0;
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

  .converter-row {
    grid-template-columns: 1fr;
  }

  .swap-button {
    width: 100%;
  }

  .programmer-digit-stack,
  .programmer-controls,
  .programmer-base-grid,
  .programmer-keys {
    grid-template-columns: 1fr;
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
