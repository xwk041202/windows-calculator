<template>
  <div class="calculator-page">
    <aside class="history-panel">
      <header class="history-header">历史记录</header>
      <div class="history-content">
        <p class="history-empty">暂无历史</p>
      </div>
    </aside>

    <main class="calculator-shell">
      <header class="top-bar">
        <h1 class="title">标准</h1>
        <span class="mode-hint">Windows10 风格计算器</span>
      </header>

      <section class="display-panel">
        <div class="expression-line">0 + 0</div>
        <div class="result-line">0</div>
      </section>

      <section class="keypad-panel">
        <div class="row row-memory">
          <button>M+</button>
          <button>M-</button>
          <button>MR</button>
          <button>MC</button>
          <button>MS</button>
          <button>M▼</button>
        </div>

        <div class="row row-operations">
          <button>%</button>
          <button>CE</button>
          <button>C</button>
          <button>⌫</button>
        </div>

        <div class="row row-operations">
          <button>1/x</button>
          <button>x²</button>
          <button>√x</button>
          <button>÷</button>
        </div>

        <div class="row row-number">
          <button>7</button>
          <button>8</button>
          <button>9</button>
          <button>×</button>
        </div>

        <div class="row row-number">
          <button>4</button>
          <button>5</button>
          <button>6</button>
          <button>-</button>
        </div>

        <div class="row row-number">
          <button>1</button>
          <button>2</button>
          <button>3</button>
          <button>+</button>
        </div>

        <div class="row row-number">
          <button>±</button>
          <button>0</button>
          <button>.</button>
          <button>=</button>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.calculator-page {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 260px 1fr;
}

.history-panel {
  border-right: 1px solid #d9d9d9;
  padding: 16px;
}

.history-header {
  font-size: 14px;
  margin-bottom: 12px;
}

.history-content {
  min-height: 200px;
}

.history-empty {
  color: #7f7f7f;
}

.calculator-shell {
  padding: 16px;
  display: grid;
  grid-template-rows: auto auto 1fr;
  gap: 14px;
}

.top-bar {
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.title {
  margin: 0;
  font-size: 28px;
}

.mode-hint {
  color: #666;
  font-size: 14px;
}

.display-panel {
  border: 1px solid #d9d9d9;
  padding: 14px;
  display: grid;
  gap: 8px;
}

.expression-line {
  text-align: right;
  color: #666;
  min-height: 22px;
}

.result-line {
  text-align: right;
  font-size: 36px;
  min-height: 42px;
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
}

.row-operations,
.row-number {
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

button {
  height: 46px;
  border: 1px solid #d0d0d0;
  background: #f5f5f5;
}

@media (max-width: 900px) {
  .calculator-page {
    grid-template-columns: 1fr;
  }

  .history-panel {
    border-right: 0;
    border-bottom: 1px solid #d9d9d9;
  }
}
</style>
