<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Profi Kalkulačka Složeného Úročení</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --primary: #2563eb;
            --secondary: #64748b;
            --bg: #f8fafc;
            --card: #ffffff;
            --text: #1e293b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
        }

        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
        }

        @media (max-width: 768px) {
            .grid { grid-template-columns: 1fr; }
        }

        .card {
            background: var(--card);
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }

        h1, h2 { margin-top: 0; color: var(--primary); }

        .input-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            font-weight: 600;
            margin-bottom: 5px;
            font-size: 0.9rem;
        }

        input, select {
            width: 100%;
            padding: 10px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            box-sizing: border-box;
            font-size: 1rem;
        }

        .results {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 20px;
        }

        .stat {
            background: #eff6ff;
            padding: 15px;
            border-radius: 8px;
            text-align: center;
        }

        .stat-value {
            font-size: 1.2rem;
            font-weight: bold;
            color: var(--primary);
        }

        .chart-container {
            margin-top: 20px;
            height: 350px;
        }

        button {
            width: 100%;
            padding: 12px;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        button:hover { background-color: #1d4ed8; }
    </style>
</head>
<body>

<div class="container">
    <h1>📈 Investiční kalkulačka</h1>
    
    <div class="grid">
        <div class="card">
            <h2>Nastavení investice</h2>
            <div class="input-group">
                <label>Počáteční investice (Kč)</label>
                <input type="number" id="initialDeposit" value="50000">
            </div>
            <div class="input-group">
                <label>Měsíční příspěvek (Kč)</label>
                <input type="number" id="monthlyContribution" value="5000">
            </div>
            <div class="input-group">
                <label>Doba investování (roky)</label>
                <input type="number" id="years" value="20">
            </div>
            <div class="input-group">
                <label>Roční zhodnocení (%)</label>
                <input type="number" id="annualReturn" value="7" step="0.1">
            </div>
            <div class="input-group">
                <label>Očekávaná inflace (%)</label>
                <input type="number" id="inflation" value="3" step="0.1">
            </div>
            <div class="input-group">
                <label>Frekvence úročení</label>
                <select id="compoundFrequency">
                    <option value="12">Měsíčně</option>
                    <option value="4">Kvartálně</option>
                    <option value="1">Ročně</option>
                </select>
            </div>

            <hr>
            <h3>Navýšení příspěvků v čase</h3>
            <div style="display: flex; gap: 10px;">
                <div class="input-group" style="flex: 1;">
                    <label>Každých (let)</label>
                    <input type="number" id="stepYears" value="5">
                </div>
                <div class="input-group" style="flex: 1;">
                    <label>Navýšit o (Kč)</label>
                    <input type="number" id="stepAmount" value="1000">
                </div>
            </div>

            <button onclick="calculate()">Vypočítat</button>
        </div>

        <div class="card">
            <h2>Výsledek</h2>
            <div class="results">
                <div class="stat">
                    <label>Budoucí hodnota</label>
                    <div id="resTotal" class="stat-value">0 Kč</div>
                </div>
                <div class="stat">
                    <label>Reálná hodnota (inflace)</label>
                    <div id="resReal" class="stat-value">0 Kč</div>
                </div>
                <div class="stat">
                    <label>Celkem vloženo</label>
                    <div id="resDeposits" class="stat-value">0 Kč</div>
                </div>
                <div class="stat">
                    <label>Celkový zisk</label>
                    <div id="resProfit" class="stat-value">0 Kč</div>
                </div>
            </div>

            <div class="chart-container">
                <canvas id="growthChart"></canvas>
            </div>
        </div>
    </div>
</div>

<script>
    let myChart = null;

    function calculate() {
        const initialDeposit = parseFloat(document.getElementById('initialDeposit').value) || 0;
        let monthlyContribution = parseFloat(document.getElementById('monthlyContribution').value) || 0;
        const years = parseInt(document.getElementById('years').value) || 0;
        const annualReturn = parseFloat(document.getElementById('annualReturn').value) / 100 || 0;
        const inflation = parseFloat(document.getElementById('inflation').value) / 100 || 0;
        const freq = parseInt(document.getElementById('compoundFrequency').value);
        const stepYears = parseInt(document.getElementById('stepYears').value) || 0;
        const stepAmount = parseFloat(document.getElementById('stepAmount').value) || 0;

        let total = initialDeposit;
        let totalDeposits = initialDeposit;
        let dataPoints = [initialDeposit];
        let labels = [0];

        const totalMonths = years * 12;
        
        for (let m = 1; m <= totalMonths; m++) {
            // Zvýšení příspěvku každých X let
            if (stepYears > 0 && m > 1 && (m - 1) % (stepYears * 12) === 0) {
                monthlyContribution += stepAmount;
            }

            // Přidání vkladu
            total += monthlyContribution;
            totalDeposits += monthlyContribution;

            // Výpočet úroku (pokud nastal čas připsání)
            if (m % (12 / freq) === 0) {
                const periodRate = annualReturn / freq;
                total *= (1 + periodRate);
            }

            // Uložit data pro graf (na konci každého roku)
            if (m % 12 === 0) {
                dataPoints.push(Math.round(total));
                labels.push(m / 12);
            }
        }

        // Výpočet reálné hodnoty po inflaci
        const realValue = total / Math.pow(1 + inflation, years);

        // Update textů
        const formatter = new Intl.NumberFormat('cs-CZ', { style: 'currency', currency: 'CZK', maximumFractionDigits: 0 });
        document.getElementById('resTotal').innerText = formatter.format(total);
        document.getElementById('resReal').innerText = formatter.format(realValue);
        document.getElementById('resDeposits').innerText = formatter.format(totalDeposits);
        document.getElementById('resProfit').innerText = formatter.format(total - totalDeposits);

        updateChart(labels, dataPoints);
    }

    function updateChart(labels, data) {
        const ctx = document.getElementById('growthChart').getContext('2d');
        
        if (myChart) {
            myChart.destroy();
        }

        myChart = new Chart(ctx, {
            type: 'line',
            data: {
                labels: labels,
                datasets: [{
                    label: 'Hodnota portfolia (Kč)',
                    data: data,
                    borderColor: '#2563eb',
                    backgroundColor: 'rgba(37, 99, 235, 0.1)',
                    fill: true,
                    tension: 0.3
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    y: {
                        beginAtZero: true,
                        ticks: {
                            callback: value => value.toLocaleString('cs-CZ') + ' Kč'
                        }
                    },
                    x: {
                        title: { display: true, text: 'Roky' }
                    }
                }
            }
        });
    }

    // Úvodní výpočet
    calculate();
</script>

</body>
</html>
