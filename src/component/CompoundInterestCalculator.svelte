<script>
  import { onMount } from "svelte";
  import Chart from "chart.js/auto";

  let seed_money = 0;
  let add_money = 0;
  let interest_rate = 0;
  let years = 0;

  let chartCanvas;
  let chart;

  let savedCases = [];
  let isDarkMode = false;

  $: money_log = calculateLog(years, seed_money, add_money, interest_rate);

  $: last_total =
    money_log.length > 0 ? money_log[money_log.length - 1].total : seed_money;
  $: total_invested = seed_money + add_money * years;
  $: return_rate = total_invested > 0 ? (last_total / total_invested) * 100 : 0;

  $: if (chart) {
    updateChart();
  }

  $: if (chart && isDarkMode !== undefined) {
    updateChartTheme();
  }

  function updateChartTheme() {
    if (!chart) return;

    chart.options.plugins = {
      ...chart.options.plugins,
      legend: {
        labels: {
          color: isDarkMode ? "#e0e0e0" : "#333",
        },
      },
    };

    chart.options.scales = {
      x: {
        ticks: { color: isDarkMode ? "#e0e0e0" : "#666" },
        grid: {
          color: isDarkMode ? "rgba(255,255,255,0.1)" : "rgba(0,0,0,0.1)",
        },
      },
      y: {
        ticks: { color: isDarkMode ? "#e0e0e0" : "#666" },
        grid: {
          color: isDarkMode ? "rgba(255,255,255,0.1)" : "rgba(0,0,0,0.1)",
        },
      },
    };

    chart.update();
  }

  function updateChart() {
    if (!chart) return;

    const labels = money_log.map((item) => item.year + "년");

    const currentDataset = {
      label: `현재 (이자율 ${interest_rate}%)`,
      data: money_log.map((item) => item.total),
      borderColor: "#10b981",
      backgroundColor: "rgba(16, 185, 129, 0.1)",
      tension: 0.4,
      fill: true,
      borderWidth: 3,
    };

    const investedDataset = {
      label: "투자 원금",
      data: money_log.map((item) => item.invested),
      borderColor: "#3b82f6",
      tension: 0.4,
      fill: false,
      borderDash: [5, 5],
      borderWidth: 2,
    };

    const caseDatasets = savedCases.map((c) => ({
      label: c.name,
      data: c.data,
      borderColor: c.color,
      tension: 0.4,
      fill: false,
      borderWidth: 2,
    }));

    chart.data.labels = labels;
    chart.data.datasets = [currentDataset, investedDataset, ...caseDatasets];
    chart.update();
  }

  onMount(() => {
    const ctx = chartCanvas.getContext("2d");
    chart = new Chart(ctx, {
      type: "line",
      data: {
        labels: [],
        datasets: [],
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: {
          mode: "index",
          intersect: false,
        },
        plugins: {
          legend: {
            position: "top",
            labels: {
              padding: 15,
              font: {
                size: 12,
                weight: "bold",
              },
            },
          },
          tooltip: {
            backgroundColor: "rgba(0, 0, 0, 0.8)",
            padding: 12,
            titleFont: {
              size: 14,
            },
            bodyFont: {
              size: 13,
            },
          },
        },
        scales: {
          x: {
            grid: {
              display: true,
            },
          },
          y: {
            grid: {
              display: true,
            },
            ticks: {
              callback: function (value) {
                return value.toLocaleString() + "원";
              },
            },
          },
        },
      },
    });
  });

  function calculateLog(years, seed, monthly, rate) {
    let log = [];
    let current_total = seed;
    const annual_rate_multiplier = 1 + rate / 100;

    for (let i = 1; i <= years; i++) {
      if (i === 1) {
        current_total = (seed + monthly) * annual_rate_multiplier;
      } else {
        current_total = (current_total + monthly) * annual_rate_multiplier;
      }
      log.push({
        year: i,
        total: Math.round(current_total),
        invested: seed + monthly * i,
      });
    }
    return log;
  }

  function handleCalculate() {
    years++;
  }

  function handleReset() {
    years = 0;
    seed_money = 0;
    add_money = 0;
    interest_rate = 0;
    savedCases = [];
  }

  function handleAddCase() {
    if (money_log.length === 0) return;

    const color = getRandomColor();
    savedCases = [
      ...savedCases,
      {
        name: `케이스 ${savedCases.length + 1} (이자율 ${interest_rate}%)`,
        data: money_log.map((item) => item.total),
        color: color,
      },
    ];
  }

  function toggleDarkMode() {
    isDarkMode = !isDarkMode;
  }

  function getRandomColor() {
    const colors = [
      "#ef4444",
      "#f59e0b",
      "#8b5cf6",
      "#ec4899",
      "#14b8a6",
      "#f97316",
      "#06b6d4",
      "#a855f7",
    ];
    return colors[Math.floor(Math.random() * colors.length)];
  }
</script>

<div class="calc_container" class:dark={isDarkMode}>
  <div class="main_content">
    <div class="header">
      <h2>💰 복리 계산기</h2>
      <button class="theme_toggle" on:click={toggleDarkMode} title="테마 전환">
        {isDarkMode ? "☀️" : "🌙"}
      </button>
    </div>

    <div class="content_wrapper">
      <div class="calc_input_field">
        <div class="input_row">
          <label for="seed_money">💵 시드머니</label>
          <input
            type="number"
            class="input"
            id="seed_money"
            bind:value={seed_money}
            placeholder="초기 투자금"
          />
        </div>
        <div class="input_row">
          <label for="add_money">📅 매월 넣는 돈</label>
          <input
            type="number"
            class="input"
            id="add_money"
            bind:value={add_money}
            placeholder="월 적립금"
          />
        </div>
        <div class="input_row">
          <label for="interest_rate">📈 이자율 (%)</label>
          <input
            type="number"
            step="0.1"
            class="input"
            id="interest_rate"
            bind:value={interest_rate}
            placeholder="연 이자율"
          />
        </div>
        <div class="input_row">
          <label for="years">⏰ 년수</label>
          <input
            type="number"
            class="input"
            id="years"
            bind:value={years}
            placeholder="투자 기간"
          />
        </div>
        <div class="input_row result_row">
          <label for="return_rate">💎 원금 대비</label>
          <div class="result_value">{return_rate.toFixed(1)}%</div>
        </div>

        <div class="btn_group">
          <button
            class="calc_btn primary"
            type="button"
            on:click={handleCalculate}
          >
            ➕ 계산
          </button>
          <button
            class="calc_btn secondary"
            type="button"
            on:click={handleAddCase}
          >
            📊 케이스 추가
          </button>
          <button class="calc_btn reset" type="button" on:click={handleReset}>
            🔄 초기화
          </button>
        </div>
      </div>

      <div class="chart_container">
        <canvas bind:this={chartCanvas}></canvas>
      </div>
    </div>
  </div>

  <div class="sidebar">
    <h3>📋 내역</h3>
    <div class="log">
      {#if money_log.length === 0}
        <div class="empty_state">계산 버튼을 눌러 내역을 확인하세요</div>
      {:else}
        {#each money_log as item}
          <div class="log_item">
            <span class="year">{item.year}년차</span>
            <span class="amount">{item.total.toLocaleString()}원</span>
          </div>
        {/each}
      {/if}
    </div>
  </div>
</div>

<style>
  :global(body) {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
      Ubuntu, Cantarell, sans-serif;
  }

  .calc_container {
    width: 100%;
    height: 100vh;
    display: flex;
    overflow: hidden;
    position: relative;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    transition: background 0.3s ease;
  }

  .calc_container.dark {
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  }

  .main_content {
    flex: 1;
    padding: 20px;
    display: flex;
    flex-direction: column;
    gap: 15px;
    background: rgba(255, 255, 255, 0.95);
    transition: background 0.3s ease;
    overflow: hidden;
  }

  .dark .main_content {
    background: rgba(30, 30, 46, 0.95);
  }

  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 10px;
    border-bottom: 2px solid #667eea;
  }

  .dark .header {
    border-bottom-color: #764ba2;
  }

  .header h2 {
    margin: 0;
    font-size: 1.6em;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .dark .header h2 {
    background: linear-gradient(135deg, #a78bfa 0%, #c084fc 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .theme_toggle {
    padding: 8px 12px;
    font-size: 1.3em;
    background: rgba(102, 126, 234, 0.1);
    border: 2px solid #667eea;
    border-radius: 10px;
    cursor: pointer;
    transition: all 0.3s ease;
  }

  .theme_toggle:hover {
    transform: scale(1.1);
    background: rgba(102, 126, 234, 0.2);
  }

  .dark .theme_toggle {
    background: rgba(167, 139, 250, 0.1);
    border-color: #a78bfa;
  }

  .content_wrapper {
    display: flex;
    gap: 20px;
    flex: 1;
    min-height: 0;
  }

  .calc_input_field {
    width: 350px;
    flex-shrink: 0;
    background: white;
    padding: 20px;
    border-radius: 14px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    transition: all 0.3s ease;
    height: fit-content;
  }

  .dark .calc_input_field {
    background: #1e1e2e;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
  }

  .input_row {
    display: flex;
    flex-direction: column;
    margin-bottom: 12px;
  }

  .result_row {
    background: linear-gradient(
      135deg,
      rgba(102, 126, 234, 0.1) 0%,
      rgba(118, 75, 162, 0.1) 100%
    );
    padding: 10px;
    border-radius: 10px;
    margin-top: 8px;
  }

  .dark .result_row {
    background: linear-gradient(
      135deg,
      rgba(167, 139, 250, 0.1) 0%,
      rgba(192, 132, 252, 0.1) 100%
    );
  }

  .chart_container {
    flex: 1;
    background: white;
    border-radius: 14px;
    padding: 15px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    position: relative;
    transition: all 0.3s ease;
    min-height: 0;
    display: flex;
    flex-direction: column;
  }

  .dark .chart_container {
    background: #1e1e2e;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
  }

  .chart_container canvas {
    width: 100% !important;
    height: 100% !important;
    max-height: 100%;
  }

  .sidebar {
    width: 280px;
    height: 100%;
    background: rgba(255, 255, 255, 0.98);
    border-left: 2px solid #667eea;
    padding: 20px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
    transition: all 0.3s ease;
  }

  .dark .sidebar {
    background: rgba(30, 30, 46, 0.98);
    border-left-color: #764ba2;
  }

  .sidebar h3 {
    margin: 0 0 15px 0;
    font-size: 1.2em;
    color: #667eea;
  }

  .dark .sidebar h3 {
    color: #a78bfa;
  }

  .log {
    flex: 1;
    overflow-y: auto;
    padding-right: 10px;
  }

  .log::-webkit-scrollbar {
    width: 8px;
  }

  .log::-webkit-scrollbar-track {
    background: rgba(0, 0, 0, 0.05);
    border-radius: 10px;
  }

  .log::-webkit-scrollbar-thumb {
    background: #667eea;
    border-radius: 10px;
  }

  .dark .log::-webkit-scrollbar-thumb {
    background: #a78bfa;
  }

  .empty_state {
    text-align: center;
    padding: 40px 20px;
    color: #999;
    font-style: italic;
  }

  .log_item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 15px;
    margin-bottom: 8px;
    background: linear-gradient(
      135deg,
      rgba(102, 126, 234, 0.05) 0%,
      rgba(118, 75, 162, 0.05) 100%
    );
    border-radius: 10px;
    border-left: 4px solid #667eea;
    transition: all 0.2s ease;
  }

  .log_item:hover {
    transform: translateX(5px);
    box-shadow: 0 2px 8px rgba(102, 126, 234, 0.2);
  }

  .dark .log_item {
    background: linear-gradient(
      135deg,
      rgba(167, 139, 250, 0.1) 0%,
      rgba(192, 132, 252, 0.1) 100%
    );
    border-left-color: #a78bfa;
  }

  .dark .log_item:hover {
    box-shadow: 0 2px 8px rgba(167, 139, 250, 0.3);
  }

  .year {
    font-weight: bold;
    color: #667eea;
  }

  .dark .year {
    color: #a78bfa;
  }

  .amount {
    font-weight: bold;
    color: #333;
    font-size: 1.1em;
  }

  .dark .amount {
    color: #e0e0e0;
  }

  label {
    display: block;
    font-weight: 600;
    color: #333;
    margin-bottom: 6px;
    transition: color 0.3s ease;
    font-size: 0.95em;
  }

  .dark label {
    color: #e0e0e0;
  }

  input {
    padding: 10px 14px;
    width: 100%;
    border: 2px solid #e0e0e0;
    border-radius: 8px;
    font-size: 0.95em;
    transition: all 0.3s ease;
    background: white;
    color: #333;
    box-sizing: border-box;
  }

  input:focus {
    outline: none;
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  }

  .dark input {
    background: #2a2a3e;
    border-color: #3a3a4e;
    color: #e0e0e0;
  }

  .dark input:focus {
    border-color: #a78bfa;
    box-shadow: 0 0 0 3px rgba(167, 139, 250, 0.1);
  }

  input::placeholder {
    color: #999;
  }

  .result_value {
    padding: 10px 14px;
    font-size: 1.1em;
    font-weight: bold;
    color: #667eea;
    text-align: center;
    background: white;
    border-radius: 8px;
  }

  .dark .result_value {
    color: #a78bfa;
    background: #2a2a3e;
  }

  .btn_group {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 15px;
  }

  button.calc_btn {
    width: 100%;
    padding: 12px 20px;
    cursor: pointer;
    border: none;
    border-radius: 10px;
    color: white;
    font-weight: bold;
    font-size: 0.95em;
    transition: all 0.3s ease;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  }

  button.calc_btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
  }

  button.calc_btn:active {
    transform: translateY(0);
  }

  button.calc_btn.primary {
    background: linear-gradient(135deg, #10b981 0%, #059669 100%);
  }

  button.calc_btn.secondary {
    background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  }

  button.calc_btn.reset {
    background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
  }

  @media (max-width: 1024px) {
    .content_wrapper {
      flex-direction: column;
    }

    .calc_input_field {
      width: 100%;
    }

    .chart_container {
      min-height: 300px;
    }
  }

  @media (max-width: 768px) {
    .calc_container {
      flex-direction: column;
    }

    .main_content {
      padding: 20px;
    }

    .sidebar {
      width: 100%;
      height: auto;
      max-height: 400px;
      border-left: none;
      border-top: 3px solid #667eea;
    }

    .dark .sidebar {
      border-top-color: #764ba2;
    }
  }

  @media (max-width: 480px) {
    .main_content {
      padding: 15px;
      gap: 15px;
    }

    .header h2 {
      font-size: 1.5em;
    }

    .theme_toggle {
      font-size: 1.2em;
      padding: 8px 12px;
    }

    .calc_input_field {
      padding: 20px;
    }

    .chart_container {
      min-height: 250px;
      padding: 15px;
    }
  }
</style>
