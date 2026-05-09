<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>成都第二分公司 4 月流水波动诊断 - 三层下钻</title>
    <script src="https://cdn.jsdelivr.net/npm/echarts@5.4.3/dist/echarts.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: '微软雅黑', sans-serif; background: #0f1923; color: #e0e6ed; }
        
        .header {
            background: linear-gradient(135deg, #1a2332 0%, #2d3748 100%);
            padding: 25px 40px;
            border-bottom: 2px solid #667eea;
            display: flex; justify-content: space-between; align-items: center;
        }
        .header h1 { font-size: 24px; color: #fff; }
        .header .subtitle { font-size: 13px; color: #8899aa; margin-top: 5px; }
        
        .breadcrumb {
            background: #1a2332;
            padding: 12px 40px;
            display: flex; align-items: center; gap: 8px;
            border-bottom: 1px solid #2d3748;
            font-size: 14px;
        }
        .breadcrumb-item {
            color: #667eea;
            cursor: pointer;
            padding: 4px 12px;
            border-radius: 4px;
            transition: all 0.3s;
        }
        .breadcrumb-item:hover { background: rgba(102,126,234,0.15); }
        .breadcrumb-item.active { color: #fff; background: #667eea; cursor: default; }
        .breadcrumb-sep { color: #4a5568; }
        
        .main { display: flex; height: calc(100vh - 130px); }
        
        .sidebar {
            width: 280px;
            background: #1a2332;
            border-right: 1px solid #2d3748;
            overflow-y: auto;
            padding: 15px;
        }
        .sidebar-title {
            font-size: 13px;
            color: #8899aa;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 12px;
            padding-bottom: 8px;
            border-bottom: 1px solid #2d3748;
        }
        .sidebar-item {
            padding: 10px 14px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            margin-bottom: 4px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .sidebar-item:hover { background: rgba(102,126,234,0.1); }
        .sidebar-item.active { background: rgba(102,126,234,0.2); border-left: 3px solid #667eea; }
        .sidebar-item .name { font-size: 14px; color: #e0e6ed; }
        .sidebar-item .value { font-size: 12px; color: #8899aa; }
        .sidebar-item .badge {
            font-size: 10px;
            padding: 2px 8px;
            border-radius: 10px;
            font-weight: bold;
        }
        .badge-high { background: rgba(72,199,142,0.2); color: #48c78e; }
        .badge-mid { background: rgba(255,183,77,0.2); color: #ffb74d; }
        .badge-low { background: rgba(255,82,82,0.2); color: #ff5252; }
        
        .chart-area {
            flex: 1;
            padding: 20px;
            display: flex;
            flex-direction: column;
        }
        
        .chart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        .chart-title { font-size: 18px; font-weight: bold; color: #fff; }
        .chart-desc { font-size: 12px; color: #8899aa; margin-top: 4px; }
        
        .chart-actions {
            display: flex; gap: 10px;
        }
        .chart-actions button {
            padding: 6px 16px;
            border: 1px solid #4a5568;
            border-radius: 6px;
            background: transparent;
            color: #e0e6ed;
            cursor: pointer;
            font-size: 12px;
            transition: all 0.3s;
        }
        .chart-actions button:hover { border-color: #667eea; color: #667eea; }
        .chart-actions button.active { background: #667eea; border-color: #667eea; color: #fff; }
        
        #mainChart { flex: 1; min-height: 400px; }
        
        .stats-bar {
            display: flex; gap: 20px; margin-top: 15px;
            background: #1a2332;
            padding: 15px 20px;
            border-radius: 10px;
        }
        .stat-item { flex: 1; text-align: center; }
        .stat-value { font-size: 20px; font-weight: bold; color: #667eea; }
        .stat-label { font-size: 11px; color: #8899aa; margin-top: 4px; }
        
        .tooltip-custom {
            background: rgba(26,35,50,0.95) !important;
            border: 1px solid #4a5568 !important;
            border-radius: 8px !important;
            padding: 12px !important;
        }
        
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #1a2332; }
        ::-webkit-scrollbar-thumb { background: #4a5568; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #667eea; }
    </style>
</head>
<body>
    <div class="header">
        <div>
            <h1>📊 成都第二分公司 · 4 月流水波动诊断</h1>
            <div class="subtitle">三层下钻分析：小组 → 运营 → 主播 | 2026-04-01 至 2026-04-30</div>
        </div>
        <div class="chart-actions">
            <button onclick="setChartType('line')" class="active" id="btnLine">📈 折线图</button>
            <button onclick="setChartType('bar')" id="btnBar">📊 柱状图</button>
            <button onclick="setChartType('area')" id="btnArea">🏔️ 面积图</button>
        </div>
    </div>
    
    <div class="breadcrumb" id="breadcrumb">
        <span class="breadcrumb-item active">🏢 全部小组</span>
    </div>
    
    <div class="main">
        <div class="sidebar" id="sidebar"></div>
        <div class="chart-area">
            <div class="chart-header">
                <div>
                    <div class="chart-title" id="chartTitle">各小组每日流水波动</div>
                    <div class="chart-desc" id="chartDesc">点击左侧小组名称或图例下钻到运营层级 · 点击折线高亮显示</div>
                </div>
            </div>
            <div id="mainChart"></div>
            <div class="stats-bar" id="statsBar"></div>
        </div>
    </div>

    <script>
    // 加载数据
    let DATA = null;
    let chart = null;
    let currentLevel = 'group'; // group / operator / anchor
    let currentGroup = null;
    let currentOperator = null;
    let chartType = 'line';
    let highlightedSeries = null;

    // 颜色方案
    const COLORS = [
        '#667eea', '#48c78e', '#ff6b6b', '#ffd93d', '#6bcb77',
        '#4d96ff', '#ff6f91', '#845ec2', '#ff9671', '#00c9a7',
        '#c34a36', '#008b74', '#b39cd0', '#00d2fc', '#ff8066',
        '#d5cabd', '#00c2a8', '#e8a87c', '#95e1d3', '#f38181',
        '#aa96da', '#fcbad3', '#a8d8ea', '#eaffd0', '#fce38a',
        '#f9ed69', '#f08a5d', '#b83b5e', '#6a2c70', '#3d5a80',
        '#98c1d9', '#e0fbfc', '#ee6c4d', '#293241', '#457b9d',
        '#a8dadc', '#f1faee', '#e63946', '#264653', '#2a9d8f',
    ];

    fetch('cd2_drilldown_data.json')
        .then(r => r.json())
        .then(data => {
            DATA = data;
            chart = echarts.init(document.getElementById('mainChart'));
            renderGroupLevel();
            window.addEventListener('resize', () => chart.resize());
        });

    function formatMoney(v) {
        if (v >= 10000) return (v / 10000).toFixed(1) + '万';
        return v.toLocaleString() + '元';
    }

    function formatDate(d) {
        return d.replace('2026-04-', '4/');
    }

    function calcCV(arr) {
        const nonZero = arr.filter(v => v > 0);
        if (nonZero.length < 2) return 0;
        const mean = nonZero.reduce((a, b) => a + b, 0) / nonZero.length;
        const std = Math.sqrt(nonZero.reduce((a, b) => a + Math.pow(b - mean, 2), 0) / nonZero.length);
        return mean > 0 ? (std / mean * 100) : 0;
    }

    function getVolatilityBadge(cv) {
        if (cv < 30) return { text: '低波动', cls: 'badge-high' };
        if (cv < 80) return { text: '中波动', cls: 'badge-mid' };
        return { text: '高波动', cls: 'badge-low' };
    }

    // ============ Level 1: 小组 ============
    function renderGroupLevel() {
        currentLevel = 'group';
        currentGroup = null;
        currentOperator = null;
        highlightedSeries = null;

        const groups = Object.entries(DATA.groups)
            .filter(([name]) => name !== '黄兴宇组')
            .sort((a, b) => b[1].total - a[1].total);
        const dates = DATA.dates.map(formatDate);

        // 侧边栏
        let sidebarHTML = '<div class="sidebar-title">📋 小组列表（按流水排序）</div>';
        groups.forEach(([name, info]) => {
            const cv = calcCV(info.daily);
            const badge = getVolatilityBadge(cv);
            sidebarHTML += `
                <div class="sidebar-item" onclick="drillToOperator('${name.replace(/'/g, "\\'")}')">
                    <div>
                        <div class="name">${name}</div>
                        <div class="value">¥${formatMoney(info.total)} · CV ${cv.toFixed(0)}%</div>
                    </div>
                    <span class="badge ${badge.cls}">${badge.text}</span>
                </div>`;
        });
        document.getElementById('sidebar').innerHTML = sidebarHTML;

        // 面包屑
        document.getElementById('breadcrumb').innerHTML = '<span class="breadcrumb-item active">🏢 全部小组</span>';
        document.getElementById('chartTitle').textContent = '各小组每日流水波动';
        document.getElementById('chartDesc').textContent = '点击左侧小组名称或双击折线下钻到运营层级 · 单击折线高亮显示';

        // 图表
        const series = groups.map(([name, info], i) => ({
            name: name,
            type: chartType === 'area' ? 'line' : chartType,
            data: info.daily,
            smooth: true,
            symbol: 'circle',
            symbolSize: 4,
            lineStyle: { width: 2 },
            areaStyle: chartType === 'area' ? { opacity: 0.1 } : undefined,
            itemStyle: { color: COLORS[i % COLORS.length] },
            emphasis: {
                focus: 'series',
                lineStyle: { width: 4 },
                itemStyle: { borderWidth: 3 }
            }
        }));

        const option = {
            tooltip: {
                trigger: 'axis',
                backgroundColor: 'rgba(26,35,50,0.95)',
                borderColor: '#4a5568',
                textStyle: { color: '#e0e6ed', fontSize: 12 },
                formatter: function(params) {
                    let html = `<div style="font-weight:bold;margin-bottom:8px;color:#fff">${params[0].name}</div>`;
                    const sorted = [...params].sort((a, b) => b.value - a.value);
                    sorted.forEach(p => {
                        if (p.value > 0) {
                            html += `<div style="display:flex;justify-content:space-between;gap:20px;margin:3px 0">
                                <span>${p.marker} ${p.seriesName}</span>
                                <span style="font-weight:bold">¥${p.value.toLocaleString()}</span>
                            </div>`;
                        }
                    });
                    return html;
                }
            },
            legend: {
                data: groups.map(([name]) => name),
                textStyle: { color: '#8899aa', fontSize: 11 },
                top: 5,
                type: 'scroll'
            },
            grid: { left: '3%', right: '3%', bottom: '8%', top: '50px', containLabel: true },
            xAxis: {
                type: 'category',
                data: dates,
                axisLine: { lineStyle: { color: '#4a5568' } },
                axisLabel: { color: '#8899aa', fontSize: 11, rotate: 45 },
                splitLine: { show: false }
            },
            yAxis: {
                type: 'value',
                axisLine: { lineStyle: { color: '#4a5568' } },
                axisLabel: { color: '#8899aa', formatter: v => formatMoney(v) },
                splitLine: { lineStyle: { color: '#2d3748', type: 'dashed' } }
            },
            series: series,
            dataZoom: [
                { type: 'inside', start: 0, end: 100 },
                { type: 'slider', start: 0, end: 100, height: 20, bottom: 5,
                  borderColor: '#4a5568', fillerColor: 'rgba(102,126,234,0.2)',
                  handleStyle: { color: '#667eea' },
                  textStyle: { color: '#8899aa' }
                }
            ]
        };

        chart.setOption(option, true);
        chart.off('dblclick');
        chart.on('dblclick', function(params) {
            if (params.seriesName && DATA.groups[params.seriesName]) {
                drillToOperator(params.seriesName);
            }
        });

        // 统计栏
        const totalRev = groups.reduce((s, [, info]) => s + info.total, 0);
        const avgDaily = totalRev / 30;
        const allDaily = DATA.dates.map((_, i) => groups.reduce((s, [, info]) => s + info.daily[i], 0));
        const totalCV = calcCV(allDaily);
        document.getElementById('statsBar').innerHTML = `
            <div class="stat-item"><div class="stat-value">¥${formatMoney(totalRev)}</div><div class="stat-label">4 月总流水</div></div>
            <div class="stat-item"><div class="stat-value">¥${formatMoney(avgDaily)}</div><div class="stat-label">日均流水</div></div>
            <div class="stat-item"><div class="stat-value">${groups.length}</div><div class="stat-label">活跃小组</div></div>
            <div class="stat-item"><div class="stat-value">${totalCV.toFixed(1)}%</div><div class="stat-label">整体波动率 (CV)</div></div>
        `;
    }

    // ============ Level 2: 运营 ============
    function drillToOperator(groupName) {
        currentLevel = 'operator';
        currentGroup = groupName;
        currentOperator = null;
        highlightedSeries = null;

        const groupInfo = DATA.groups[groupName];
        const operators = Object.entries(groupInfo.operators).sort((a, b) => b[1].total - a[1].total);
        const dates = DATA.dates.map(formatDate);

        // 侧边栏
        let sidebarHTML = `<div class="sidebar-title">👤 ${groupName} · 运营列表</div>`;
        operators.forEach(([name, info]) => {
            const cv = calcCV(info.daily);
            const badge = getVolatilityBadge(cv);
            const anchorCount = Object.keys(info.anchors).length;
            sidebarHTML += `
                <div class="sidebar-item" onclick="drillToAnchor('${name.replace(/'/g, "\\'")}')">
                    <div>
                        <div class="name">${name}</div>
                        <div class="value">¥${formatMoney(info.total)} · ${anchorCount}人 · CV ${cv.toFixed(0)}%</div>
                    </div>
                    <span class="badge ${badge.cls}">${badge.text}</span>
                </div>`;
        });
        document.getElementById('sidebar').innerHTML = sidebarHTML;

        // 面包屑
        document.getElementById('breadcrumb').innerHTML = `
            <span class="breadcrumb-item" onclick="renderGroupLevel()">🏢 全部小组</span>
            <span class="breadcrumb-sep">›</span>
            <span class="breadcrumb-item active">👥 ${groupName}</span>`;
        document.getElementById('chartTitle').textContent = `${groupName} · 各运营每日流水波动`;
        document.getElementById('chartDesc').textContent = '点击左侧运营名称或双击折线下钻到主播层级 · 单击折线高亮显示';

        // 图表
        const series = operators.map(([name, info], i) => ({
            name: name,
            type: chartType === 'area' ? 'line' : chartType,
            data: info.daily,
            smooth: true,
            symbol: 'circle',
            symbolSize: 5,
            lineStyle: { width: 2.5 },
            areaStyle: chartType === 'area' ? { opacity: 0.15 } : undefined,
            itemStyle: { color: COLORS[i % COLORS.length] },
            emphasis: {
                focus: 'series',
                lineStyle: { width: 5 },
                itemStyle: { borderWidth: 3 }
            }
        }));

        const option = {
            tooltip: {
                trigger: 'axis',
                backgroundColor: 'rgba(26,35,50,0.95)',
                borderColor: '#4a5568',
                textStyle: { color: '#e0e6ed', fontSize: 12 },
                formatter: function(params) {
                    let html = `<div style="font-weight:bold;margin-bottom:8px;color:#fff">${params[0].name}</div>`;
                    const sorted = [...params].sort((a, b) => b.value - a.value);
                    sorted.forEach(p => {
                        if (p.value > 0) {
                            html += `<div style="display:flex;justify-content:space-between;gap:20px;margin:3px 0">
                                <span>${p.marker} ${p.seriesName}</span>
                                <span style="font-weight:bold">¥${p.value.toLocaleString()}</span>
                            </div>`;
                        }
                    });
                    return html;
                }
            },
            legend: {
                data: operators.map(([name]) => name),
                textStyle: { color: '#8899aa', fontSize: 11 },
                top: 5
            },
            grid: { left: '3%', right: '3%', bottom: '8%', top: '50px', containLabel: true },
            xAxis: {
                type: 'category',
                data: dates,
                axisLine: { lineStyle: { color: '#4a5568' } },
                axisLabel: { color: '#8899aa', fontSize: 11, rotate: 45 },
                splitLine: { show: false }
            },
            yAxis: {
                type: 'value',
                axisLine: { lineStyle: { color: '#4a5568' } },
                axisLabel: { color: '#8899aa', formatter: v => formatMoney(v) },
                splitLine: { lineStyle: { color: '#2d3748', type: 'dashed' } }
            },
            series: series,
            dataZoom: [
                { type: 'inside', start: 0, end: 100 },
                { type: 'slider', start: 0, end: 100, height: 20, bottom: 5,
                  borderColor: '#4a5568', fillerColor: 'rgba(102,126,234,0.2)',
                  handleStyle: { color: '#667eea' },
                  textStyle: { color: '#8899aa' }
                }
            ]
        };

        chart.setOption(option, true);
        chart.off('dblclick');
        chart.on('dblclick', function(params) {
            if (params.seriesName && groupInfo.operators[params.seriesName]) {
                drillToAnchor(params.seriesName);
            }
        });

        // 统计栏
        const avgDaily = groupInfo.total / 30;
        const cv = calcCV(groupInfo.daily);
        document.getElementById('statsBar').innerHTML = `
            <div class="stat-item"><div class="stat-value">¥${formatMoney(groupInfo.total)}</div><div class="stat-label">4 月总流水</div></div>
            <div class="stat-item"><div class="stat-value">¥${formatMoney(avgDaily)}</div><div class="stat-label">日均流水</div></div>
            <div class="stat-item"><div class="stat-value">${operators.length}</div><div class="stat-label">运营人数</div></div>
            <div class="stat-item"><div class="stat-value">${cv.toFixed(1)}%</div><div class="stat-label">组波动率 (CV)</div></div>
        `;
    }

    // ============ Level 3: 主播 ============
    function drillToAnchor(operatorName) {
        currentLevel = 'anchor';
        currentOperator = operatorName;
        highlightedSeries = null;

        const opInfo = DATA.groups[currentGroup].operators[operatorName];
        const anchors = Object.entries(opInfo.anchors).sort((a, b) => b[1].total - a[1].total);
        const dates = DATA.dates.map(formatDate);

        // 侧边栏
        let sidebarHTML = `<div class="sidebar-title">🎤 ${operatorName} · 主播列表</div>`;
        anchors.forEach(([name, info]) => {
            const cv = calcCV(info.daily);
            const badge = getVolatilityBadge(cv);
            const liveDays = info.daily.filter(v => v > 0).length;
            sidebarHTML += `
                <div class="sidebar-item" onclick="highlightAnchor('${name.replace(/'/g, "\\'")}')">
                    <div>
                        <div class="name">${name}</div>
                        <div class="value">¥${formatMoney(info.total)} · ${liveDays}天 · CV ${cv.toFixed(0)}%</div>
                    </div>
                    <span class="badge ${badge.cls}">${badge.text}</span>
                </div>`;
        });
        document.getElementById('sidebar').innerHTML = sidebarHTML;

        // 面包屑
        document.getElementById('breadcrumb').innerHTML = `
            <span class="breadcrumb-item" onclick="renderGroupLevel()">🏢 全部小组</span>
            <span class="breadcrumb-sep">›</span>
            <span class="breadcrumb-item" onclick="drillToOperator('${currentGroup.replace(/'/g, "\\'")}')">👥 ${currentGroup}</span>
            <span class="breadcrumb-sep">›</span>
            <span class="breadcrumb-item active">👤 ${operatorName}</span>`;
        document.getElementById('chartTitle').textContent = `${currentGroup} · ${operatorName} · 各主播每日流水`;
        document.getElementById('chartDesc').textContent = '点击左侧主播名称或单击折线高亮显示 · 双击取消高亮';

        // 只显示流水排名前15的主播，其余归为"其他"
        const maxShow = 15;
        let showAnchors = anchors.slice(0, maxShow);
        let otherAnchors = anchors.slice(maxShow);

        const series = showAnchors.map(([name, info], i) => ({
            name: name,
            type: chartType === 'area' ? 'line' : chartType,
            data: info.daily,
            smooth: true,
            symbol: 'circle',
            symbolSize: 5,
            lineStyle: { width: 2 },
            areaStyle: chartType === 'area' ? { opacity: 0.1 } : undefined,
            itemStyle: { color: COLORS[i % COLORS.length] },
            emphasis: {
                focus: 'series',
                lineStyle: { width: 5 },
                itemStyle: { borderWidth: 3 }
            }
        }));

        if (otherAnchors.length > 0) {
            const otherDaily = DATA.dates.map((_, i) => 
                otherAnchors.reduce((s, [, info]) => s + info.daily[i], 0)
            );
            series.push({
                name: `其他 (${otherAnchors.length}人)`,
                type: chartType === 'area' ? 'line' : chartType,
                data: otherDaily.map(v => Math.round(v * 100) / 100),
                smooth: true,
                symbol: 'circle',
                symbolSize: 4,
                lineStyle: { width: 1.5, type: 'dashed' },
                itemStyle: { color: '#4a5568' },
                emphasis: { focus: 'series' }
            });
        }

        const option = {
            tooltip: {
                trigger: 'axis',
                backgroundColor: 'rgba(26,35,50,0.95)',
                borderColor: '#4a5568',
                textStyle: { color: '#e0e6ed', fontSize: 12 },
                confine: true,
                formatter: function(params) {
                    let html = `<div style="font-weight:bold;margin-bottom:8px;color:#fff">${params[0].name}</div>`;
                    const sorted = [...params].sort((a, b) => b.value - a.value);
                    const top = sorted.filter(p => p.value > 0).slice(0, 10);
                    top.forEach(p => {
                        html += `<div style="display:flex;justify-content:space-between;gap:20px;margin:3px 0">
                            <span>${p.marker} ${p.seriesName}</span>
                            <span style="font-weight:bold">¥${p.value.toLocaleString()}</span>
                        </div>`;
                    });
                    if (sorted.filter(p => p.value > 0).length > 10) {
                        html += `<div style="color:#8899aa;margin-top:5px">...还有 ${sorted.filter(p => p.value > 0).length - 10} 个主播</div>`;
                    }
                    return html;
                }
            },
            legend: {
                data: series.map(s => s.name),
                textStyle: { color: '#8899aa', fontSize: 10 },
                top: 5,
                type: 'scroll'
            },
            grid: { left: '3%', right: '3%', bottom: '8%', top: '50px', containLabel: true },
            xAxis: {
                type: 'category',
                data: dates,
                axisLine: { lineStyle: { color: '#4a5568' } },
                axisLabel: { color: '#8899aa', fontSize: 11, rotate: 45 },
                splitLine: { show: false }
            },
            yAxis: {
                type: 'value',
                axisLine: { lineStyle: { color: '#4a5568' } },
                axisLabel: { color: '#8899aa', formatter: v => formatMoney(v) },
                splitLine: { lineStyle: { color: '#2d3748', type: 'dashed' } }
            },
            series: series,
            dataZoom: [
                { type: 'inside', start: 0, end: 100 },
                { type: 'slider', start: 0, end: 100, height: 20, bottom: 5,
                  borderColor: '#4a5568', fillerColor: 'rgba(102,126,234,0.2)',
                  handleStyle: { color: '#667eea' },
                  textStyle: { color: '#8899aa' }
                }
            ]
        };

        chart.setOption(option, true);
        chart.off('dblclick');
        chart.on('dblclick', function() {
            // 双击取消高亮
            highlightedSeries = null;
            chart.dispatchAction({ type: 'downplay' });
        });

        // 统计栏
        const anchorCount = anchors.length;
        const avgPerCapita = opInfo.total / anchorCount;
        const cv = calcCV(opInfo.daily);
        const liveDays = opInfo.daily.filter(v => v > 0).length;
        document.getElementById('statsBar').innerHTML = `
            <div class="stat-item"><div class="stat-value">¥${formatMoney(opInfo.total)}</div><div class="stat-label">4 月总流水</div></div>
            <div class="stat-item"><div class="stat-value">${anchorCount}</div><div class="stat-label">主播数</div></div>
            <div class="stat-item"><div class="stat-value">¥${formatMoney(avgPerCapita)}</div><div class="stat-label">人均流水</div></div>
            <div class="stat-item"><div class="stat-value">${cv.toFixed(1)}%</div><div class="stat-label">波动率 (CV)</div></div>
        `;
    }

    // 高亮单个主播
    function highlightAnchor(anchorName) {
        if (highlightedSeries === anchorName) {
            highlightedSeries = null;
            chart.dispatchAction({ type: 'downplay' });
            return;
        }
        highlightedSeries = anchorName;
        chart.dispatchAction({ type: 'downplay' });
        chart.dispatchAction({ type: 'highlight', seriesName: anchorName });
    }

    // 切换图表类型
    function setChartType(type) {
        chartType = type;
        document.querySelectorAll('.chart-actions button').forEach(b => b.classList.remove('active'));
        document.getElementById('btn' + type.charAt(0).toUpperCase() + type.slice(1)).classList.add('active');
        
        if (currentLevel === 'group') renderGroupLevel();
        else if (currentLevel === 'operator') drillToOperator(currentGroup);
        else if (currentLevel === 'anchor') drillToAnchor(currentOperator);
    }
    </script>
</body>
</html>
