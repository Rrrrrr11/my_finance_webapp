<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>数据集分析可视化工具</title>
    <!-- 引入Tailwind CSS：快速美化界面 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入Chart.js：数据可视化图表 -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.8/dist/chart.umd.min.js"></script>
    <!-- 引入Papa Parse：解析CSV文件 -->
    <script src="https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js"></script>
    <!-- 自定义Tailwind配置 -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#165DFF',
                        secondary: '#36CFC9',
                        neutral: '#F5F7FA'
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .card-shadow { box-shadow: 0 4px 20px rgba(0,0,0,0.08); }
            .btn-hover { @apply hover:shadow-lg transition-all duration-300; }
        }
    </style>
</head>
<body class="bg-neutral min-h-screen">
    <!-- 页面头部 -->
    <header class="bg-white card-shadow py-6 px-4 md:px-8">
        <div class="max-w-7xl mx-auto">
            <h1 class="text-[clamp(1.5rem,3vw,2.5rem)] font-bold text-gray-800">📊 数据集分析与可视化工具</h1>
            <p class="text-gray-600 mt-2">支持CSV文件上传 | 自动统计分析 | 动态图表可视化</p>
        </div>
    </header>

    <!-- 主内容区 -->
    <main class="max-w-7xl mx-auto py-8 px-4 md:px-8 space-y-8">
        <!-- 1. 文件上传区域 -->
        <section class="bg-white rounded-xl p-6 card-shadow">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">📁 上传数据集</h2>
            <div class="flex flex-col md:flex-row items-center gap-4">
                <input 
                    type="file" 
                    id="fileInput" 
                    accept=".csv" 
                    class="file:mr-4 file:py-2 file:px-4 file:rounded-lg file:border-0 file:bg-primary file:text-white hover:file:bg-primary/90 flex-1"
                >
                <button 
                    id="uploadBtn" 
                    class="bg-primary text-white px-6 py-2 rounded-lg btn-hover w-full md:w-auto"
                >
                    开始分析数据
                </button>
            </div>
            <p class="text-sm text-gray-500 mt-3">⚠️ 仅支持 <strong>CSV格式</strong> 数据集，文件编码建议为UTF-8</p>
        </section>

        <!-- 2. 数据预览区域 (默认隐藏) -->
        <section id="previewSection" class="bg-white rounded-xl p-6 card-shadow hidden">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">👁️ 数据预览</h2>
            <div class="overflow-x-auto">
                <table id="previewTable" class="w-full border-collapse">
                    <thead class="bg-primary/10">
                        <tr class="text-left">
                            <!-- 表头动态生成 -->
                        </tr>
                    </thead>
                    <tbody id="tableBody">
                        <!-- 表格内容动态生成 -->
                    </tbody>
                </table>
            </div>
            <p class="text-sm text-gray-500 mt-3">仅展示前10行数据</p>
        </section>

        <!-- 3. 基础统计分析区域 (默认隐藏) -->
        <section id="statsSection" class="bg-white rounded-xl p-6 card-shadow hidden">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">📈 基础统计分析</h2>
            <div id="statsContainer" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                <!-- 统计指标动态生成 -->
            </div>
        </section>

        <!-- 4. 数据可视化区域 (默认隐藏) -->
        <section id="chartSection" class="bg-white rounded-xl p-6 card-shadow hidden">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">📊 数据可视化</h2>
            <div class="flex flex-wrap gap-4 mb-6">
                <select id="columnSelect" class="border rounded-lg px-4 py-2 flex-1 min-w-[200px]">
                    <!-- 数据列选项动态生成 -->
                </select>
                <button id="barChartBtn" class="bg-secondary text-white px-4 py-2 rounded-lg btn-hover">柱状图</button>
                <button id="lineChartBtn" class="bg-secondary text-white px-4 py-2 rounded-lg btn-hover">折线图</button>
                <button id="pieChartBtn" class="bg-secondary text-white px-4 py-2 rounded-lg btn-hover">饼图</button>
            </div>
            <div class="h-[400px] w-full">
                <canvas id="dataChart"></canvas>
            </div>
        </section>
    </main>

    <!-- 页脚 -->
    <footer class="bg-white card-shadow mt-12 py-4 text-center text-gray-500 text-sm">
        <p>✅ 纯前端数据集分析工具 | 无需上传服务器 | 所有数据仅在本地处理</p>
    </footer>

    <script>
        // 全局变量存储解析后的数据
        let dataset = {
            headers: [],    // 列名
            rows: [],       // 所有行数据
            numericCols: [] // 数值型列（用于统计和可视化）
        };
        let chartInstance = null; // 图表实例

        // 获取DOM元素
        const fileInput = document.getElementById('fileInput');
        const uploadBtn = document.getElementById('uploadBtn');
        const previewSection = document.getElementById('previewSection');
        const statsSection = document.getElementById('statsSection');
        const chartSection = document.getElementById('chartSection');
        const columnSelect = document.getElementById('columnSelect');

        // 1. 上传按钮点击事件
        uploadBtn.addEventListener('click', () => {
            const file = fileInput.files[0];
            if (!file) {
                alert('请先选择CSV文件！');
                return;
            }

            // 解析CSV文件
            Papa.parse(file, {
                header: true,        // 第一行作为列名
                skipEmptyLines: true,// 跳过空行
                complete: handleParsedData, // 解析完成回调
                error: (err) => alert('文件解析失败：' + err.message)
            });
        });

        // 2. 处理解析完成的数据
        function handleParsedData(results) {
            dataset.rows = results.data;
            dataset.headers = results.meta.fields;
            
            // 过滤出数值型列
            dataset.numericCols = dataset.headers.filter(col => {
                return !isNaN(parseFloat(dataset.rows[0]?.[col])) && dataset.rows[0]?.[col] !== '';
            });

            if (dataset.rows.length === 0) {
                alert('文件中无有效数据！');
                return;
            }

            // 渲染所有功能模块
            renderDataPreview();
            renderStatistics();
            renderChartOptions();
            showAllSections();
        }

        // 3. 渲染数据预览表格
        function renderDataPreview() {
            const tableHead = document.querySelector('#previewTable thead tr');
            const tableBody = document.getElementById('tableBody');
            
            // 清空表格
            tableHead.innerHTML = '';
            tableBody.innerHTML = '';

            // 渲染表头
            dataset.headers.forEach(header => {
                tableHead.innerHTML += `<th class="px-4 py-2 border-b">${header}</th>`;
            });

            // 渲染前10行数据
            const displayRows = dataset.rows.slice(0, 10);
            displayRows.forEach(row => {
                let tr = '<tr class="hover:bg-gray-50">';
                dataset.headers.forEach(header => {
                    tr += `<td class="px-4 py-2 border-b">${row[header] || '-'}</td>`;
                });
                tr += '</tr>';
                tableBody.innerHTML += tr;
            });
        }

        // 4. 渲染基础统计分析
        function renderStatistics() {
            const statsContainer = document.getElementById('statsContainer');
            statsContainer.innerHTML = '';

            // 遍历所有数值型列，计算统计指标
            dataset.numericCols.forEach(col => {
                // 提取当前列的所有数值
                const values = dataset.rows
                    .map(row => parseFloat(row[col]))
                    .filter(val => !isNaN(val));

                if (values.length === 0) return;

                // 计算核心统计指标
                const count = values.length;
                const sum = values.reduce((a, b) => a + b, 0);
                const avg = (sum / count).toFixed(2);
                const min = Math.min(...values).toFixed(2);
                const max = Math.max(...values).toFixed(2);
                const median = calculateMedian(values).toFixed(2);
                const std = calculateStd(values, avg).toFixed(2);

                // 渲染统计卡片
                statsContainer.innerHTML += `
                    <div class="bg-neutral rounded-lg p-4 card-shadow">
                        <h3 class="font-medium text-primary mb-2">${col}</h3>
                        <div class="space-y-1 text-sm">
                            <p>数据总数：${count}</p>
                            <p>平均值：${avg}</p>
                            <p>中位数：${median}</p>
                            <p>最小值：${min}</p>
                            <p>最大值：${max}</p>
                            <p>标准差：${std}</p>
                        </div>
                    </div>
                `;
            });
        }

        // 5. 渲染可视化列选项
        function renderChartOptions() {
            columnSelect.innerHTML = '';
            dataset.numericCols.forEach(col => {
                columnSelect.innerHTML += `<option value="${col}">${col}</option>`;
            });
        }

        // 6. 生成图表（柱状图/折线图/饼图）
        function createChart(type) {
            const selectedCol = columnSelect.value;
            const values = dataset.rows
                .map(row => parseFloat(row[selectedCol]))
                .filter(val => !isNaN(val));
            
            // 标签：数据序号
            const labels = values.map((_, index) => `数据${index + 1}`);

            // 销毁旧图表
            if (chartInstance) chartInstance.destroy();

            // 创建新图表
            const ctx = document.getElementById('dataChart').getContext('2d');
            chartInstance = new Chart(ctx, {
                type: type,
                data: {
                    labels: labels,
                    datasets: [{
                        label: selectedCol,
                        data: values,
                        backgroundColor: 'rgba(22, 93, 255, 0.3)',
                        borderColor: '#165DFF',
                        borderWidth: 2
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        title: { display: true, text: `${selectedCol} - ${type === 'pie' ? '饼图' : type === 'line' ? '折线图' : '柱状图'}` }
                    }
                }
            });
        }

        // 图表按钮绑定事件
        document.getElementById('barChartBtn').addEventListener('click', () => createChart('bar'));
        document.getElementById('lineChartBtn').addEventListener('click', () => createChart('line'));
        document.getElementById('pieChartBtn').addEventListener('click', () => createChart('pie'));

        // 辅助函数：计算中位数
        function calculateMedian(values) {
            const sorted = [...values].sort((a, b) => a - b);
            const mid = Math.floor(sorted.length / 2);
            return sorted.length % 2 === 0 ? (sorted[mid - 1] + sorted[mid]) / 2 : sorted[mid];
        }

        // 辅助函数：计算标准差
        function calculateStd(values, mean) {
            const squareDiffs = values.map(val => Math.pow(val - mean, 2));
            const avgSquareDiff = squareDiffs.reduce((a, b) => a + b, 0) / values.length;
            return Math.sqrt(avgSquareDiff);
        }

        // 显示所有功能区域
        function showAllSections() {
            previewSection.classList.remove('hidden');
            statsSection.classList.remove('hidden');
            chartSection.classList.remove('hidden');
        }
    </script>
</body>
</html>