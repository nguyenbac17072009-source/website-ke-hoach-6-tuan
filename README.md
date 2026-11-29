<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kế hoạch học tập Địa lí</title>

<style>
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #eef3f8;
    margin: 0;
    padding: 30px 15px;
    color: #263445;
}

.container {
    max-width: 1450px;
    margin: auto;
    background: white;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.08);
}

h1 {
    text-align: center;
    color: #174b75;
    margin-bottom: 8px;
}

.subtitle {
    text-align: center;
    color: #718096;
    margin-bottom: 30px;
}

/* BẢNG THỐNG KÊ */

.dashboard {
    display: flex;
    gap: 15px;
    margin-bottom: 25px;
    flex-wrap: wrap;
}

.card {
    flex: 1;
    min-width: 150px;
    padding: 18px;
    background: #edf6ff;
    border-radius: 10px;
    text-align: center;
}

.card h3 {
    font-size: 14px;
    color: #607d98;
    margin: 0 0 10px;
}

.card p {
    font-size: 25px;
    font-weight: bold;
    color: #1769aa;
    margin: 0;
}

/* THANH TIẾN ĐỘ */

.progress-container {
    background: #e5eaf0;
    height: 12px;
    border-radius: 20px;
    margin-bottom: 25px;
    overflow: hidden;
}

.progress-total {
    background: linear-gradient(90deg, #1687d9, #38b982);
    height: 100%;
    width: 0%;
    transition: 0.3s;
}

/* BẢNG CHÍNH */

.table-wrapper {
    overflow-x: auto;
}

table {
    width: 100%;
    min-width: 950px;
    border-collapse: collapse;
    table-layout: fixed;
}

th, td {
    border: 1px solid #cbd5e1;
    padding: 12px 10px;
    text-align: center;
    vertical-align: middle;
}

th {
    background: #174b75;
    color: white;
    font-size: 15px;
    height: 55px;
}

th:nth-child(1) {
    width: 17%;
}

th:nth-child(2) {
    width: 38%;
}

th:nth-child(3) {
    width: 19%;
}

th:nth-child(4) {
    width: 26%;
}

td {
    font-size: 14px;
}

.week {
    background: #dceeff;
    color: #174b75;
    font-weight: bold;
    font-size: 17px;
}

.day {
    font-weight: bold;
    color: #40566e;
    background: #f5f8fc;
}

.task {
    text-align: left;
    white-space: pre-line;
    line-height: 1.6;
    padding: 13px;
}

tr:nth-child(even) td:not(.week) {
    background-color: #fbfdff;
}

tr:hover td:not(.week) {
    background-color: #f0f7ff;
}

/* Ô NHẬP TIẾN ĐỘ */

.percent-box {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 5px;
}

.percent-input {
    width: 65px;
    padding: 8px 5px;
    border: 1px solid #b9c9d9;
    border-radius: 6px;
    text-align: center;
    font-size: 14px;
    outline: none;
}

.percent-input:focus,
.note-input:focus {
    border-color: #1687d9;
    box-shadow: 0 0 4px #1687d955;
}

.percent-bar {
    width: 85%;
    height: 7px;
    margin: 9px auto 0;
    background: #e5eaf0;
    border-radius: 10px;
    overflow: hidden;
}

.percent-fill {
    height: 100%;
    width: 0%;
    background: #27ae79;
    transition: 0.3s;
}

/* Ô GHI CHÚ */

.note-input {
    width: 100%;
    min-height: 48px;
    resize: vertical;
    padding: 8px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font-family: Arial;
    font-size: 13px;
    outline: none;
}

/* NÚT CHỨC NĂNG */

.buttons {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 25px;
    flex-wrap: wrap;
}

button {
    padding: 11px 22px;
    border: none;
    border-radius: 7px;
    cursor: pointer;
    font-size: 14px;
    font-weight: bold;
}

.save-btn {
    background: #1687d9;
    color: white;
}

.reset-btn {
    background: #e8edf3;
    color: #40566e;
}

button:hover {
    opacity: 0.85;
}

.footer {
    text-align: center;
    color: #8292a4;
    margin-top: 25px;
    font-size: 13px;
}

@media print {
    body {
        background: white;
        padding: 0;
    }

    .container {
        box-shadow: none;
        padding: 5px;
    }

    .buttons {
        display: none;
    }
}
</style>
</head>

<body>

<div class="container">

<h1>📚 KẾ HOẠCH HỌC TẬP ĐỊA LÍ</h1>
<p class="subtitle">Lộ trình học tập và ôn luyện trong 6 tuần</p>

<div class="dashboard">

    <div class="card">
        <h3>TỔNG SỐ NHIỆM VỤ</h3>
        <p id="total">42</p>
    </div>

    <div class="card">
        <h3>ĐÃ HOÀN THÀNH</h3>
        <p id="completed">0</p>
    </div>

    <div class="card">
        <h3>TIẾN ĐỘ CHUNG</h3>
        <p id="overall">0%</p>
    </div>

</div>

<div class="progress-container">
    <div class="progress-total" id="totalBar"></div>
</div>

<div class="table-wrapper">

<table>

<thead>
<tr>
    <th colspan="2">Thời gian</th>
    <th>Tên nhiệm vụ</th>
    <th>Tỉ lệ hoàn thành</th>
    <th>Ghi chú</th>
</tr>
</thead>

<tbody id="tableBody"></tbody>

</table>

</div>

<div class="buttons">
    <button class="save-btn" onclick="saveData()">
        💾 Lưu dữ liệu
    </button>

    <button class="reset-btn" onclick="window.print()">
        🖨️ In kế hoạch
    </button>

    <button class="reset-btn" onclick="resetData()">
        ↻ Đặt lại dữ liệu
    </button>
</div>

<div class="footer">
    Kế hoạch học tập cá nhân | Dữ liệu được lưu trên trình duyệt
</div>

</div>

<script>

// DANH SÁCH NHIỆM VỤ

const weeks = [
{
    name: "Tuần 1",
    tasks: [
        ["Thứ 2", "Học: Vị trí địa lí\nĐiều kiện tự nhiên\nTài nguyên thiên nhiên"],
        ["Thứ 3", "Học:\nKhí hậu Việt Nam"],
        ["Thứ 4", "Học:\nĐịa hình Việt Nam"],
        ["Thứ 5", "Học:\nSông ngòi Việt Nam"],
        ["Thứ 6", "Học:\nSinh vật và đất Việt Nam"],
        ["Thứ 7", "Học:\nSự phân hóa thiên nhiên"],
        ["Chủ nhật", "Học:\nThiên tai, thời tiết\ncực đoan và cách phòng\ntránh"]
    ]
},

{
    name: "Tuần 2",
    tasks: [
        ["Thứ 2", "Ôn tập: Ảnh hưởng của\nvị trí địa lí, điều kiện tự\nnhiên và tài nguyên thiên\nnhiên"],
        ["Thứ 3", "Ôn tập: Khí hậu Việt Nam"],
        ["Thứ 4", "Ôn tập: Địa hình\nViệt Nam"],
        ["Thứ 5", "Ôn tập: Sông ngòi\nViệt Nam"],
        ["Thứ 6", "Ôn tập: Sinh vật và đất"],
        ["Thứ 7", "Ôn tập: Sự phân hóa\nthiên nhiên"],
        ["Chủ nhật", "Ôn tập: Thiên tai và\ncách phòng tránh"]
    ]
},

{
    name: "Tuần 3",
    tasks: [
        ["Thứ 2", "Học: Một số vấn đề về\ndân cư Việt Nam"],
        ["Thứ 3", "Học: Đô thị hóa"],
        ["Thứ 4", "Học: Địa lí 10 - Các quyển\ntrên Trái Đất"],
        ["Thứ 5", "Học: Địa lí 10 - Đặc điểm\ntự nhiên của Trái Đất"],
        ["Thứ 6", "Học: Địa lí 11 - Các xu\nhướng kinh tế thế giới\nvà ảnh hưởng của nó\ntới Việt Nam"],
        ["Thứ 7", "Học: Địa lí 11 - Một số\nkhu vực và quốc gia"],
        ["Chủ nhật", "Ôn tập: Địa lí dân cư"]
    ]
},

{
    name: "Tuần 4",
    tasks: [
        ["Thứ 2", "Ôn tập: Kĩ năng tính toán"],
        ["Thứ 3", "Ôn tập: Các loại biểu đồ"],
        ["Thứ 4", "Ôn tập: Mẹo nhận biết\nđúng - sai"],
        ["Thứ 5", "Ôn tập: Phân tích và sửa\nlỗi sai"],
        ["Thứ 6", "Học: Chuyển dịch cơ cấu\nkinh tế"],
        ["Thứ 7", "Học: Ngành Nông nghiệp"],
        ["Chủ nhật", "Học: Ngành Lâm nghiệp"]
    ]
},

{
    name: "Tuần 5",
    tasks: [
        ["Thứ 2", "Học: Ngành Thủy sản"],
        ["Thứ 3", "Học: Vấn đề phát triển và\nphân bố công nghiệp"],
        ["Thứ 4", "Học: Một số ngành\ncông nghiệp"],
        ["Thứ 5", "Ôn tập: Nông - Lâm nghiệp\nThủy sản"],
        ["Thứ 6", "Ôn tập: Công nghiệp\nViệt Nam"],
        ["Thứ 7", "Học: Xu hướng xanh,\nthông minh, sự phát\ntriển bền vững của\ncác ngành kinh tế"],
        ["Chủ nhật", "Học: Liên kết chuỗi giá\ntrị và hợp tác quốc tế"]
    ]
},

{
    name: "Tuần 6",
    tasks: [
        ["Thứ 2", "Rà soát kiến thức"],
        ["Thứ 3", ""],
        ["Thứ 4", "Ôn tập và luyện thi"],
        ["Thứ 5", ""],
        ["Thứ 6", ""],
        ["Thứ 7", ""],
        ["Chủ nhật", ""]
    ]
}

];

// TẠO BẢNG

const tbody = document.getElementById("tableBody");

let index = 0;

weeks.forEach((week, weekIndex) => {

    week.tasks.forEach((task, dayIndex) => {

        const row = document.createElement("tr");

        // CỘT TUẦN

        if (dayIndex === 0) {

            const weekCell = document.createElement("td");

            weekCell.className = "week";
            weekCell.rowSpan = 7;
            weekCell.textContent = week.name;

            row.appendChild(weekCell);
        }

        // CỘT THỨ

        const dayCell = document.createElement("td");

        dayCell.className = "day";
        dayCell.textContent = task[0];

        row.appendChild(dayCell);

        // CỘT NHIỆM VỤ

        if (weekIndex === 5 && dayIndex === 0) {

            const taskCell = document.createElement("td");

            taskCell.className = "task";
            taskCell.rowSpan = 2;
            taskCell.textContent = task[1];

            row.appendChild(taskCell);

        } else if (weekIndex === 5 && dayIndex === 1) {

            // Đã gộp với nhiệm vụ của Thứ 2.

        } else if (weekIndex === 5 && dayIndex === 2) {

            const taskCell = document.createElement("td");

            taskCell.className = "task";
            taskCell.rowSpan = 5;
            taskCell.textContent = task[1];

            row.appendChild(taskCell);

        } else if (weekIndex === 5 && dayIndex > 2) {

            // Đã gộp với nhiệm vụ của Thứ 4.

        } else {

            const taskCell = document.createElement("td");

            taskCell.className = "task";
            taskCell.textContent = task[1];

            row.appendChild(taskCell);
        }

        // CỘT TỈ LỆ HOÀN THÀNH

        const percentCell = document.createElement("td");

        percentCell.innerHTML = `
            <div class="percent-box">
                <input
                    type="number"
                    min="0"
                    max="100"
                    class="percent-input"
                    data-index="${index}"
                    placeholder="0"
                    onchange="updateProgress(this)"
                >
                <span>%</span>
            </div>

            <div class="percent-bar">
                <div class="percent-fill"></div>
            </div>
        `;

        row.appendChild(percentCell);

        // CỘT GHI CHÚ

        const noteCell = document.createElement("td");

        noteCell.innerHTML = `
            <textarea
                class="note-input"
                data-index="${index}"
                placeholder="Nhập ghi chú..."
                onchange="saveData()"
            ></textarea>
        `;

        row.appendChild(noteCell);

        tbody.appendChild(row);

        index++;

    });

});

// CẬP NHẬT TIẾN ĐỘ

function updateProgress(input) {

    let value = Number(input.value);

    if (input.value === "") {
        value = 0;
    }

    value = Math.max(0, Math.min(100, value));

    input.value = value;

    const bar = input.closest("td").querySelector(".percent-fill");

    bar.style.width = value + "%";

    if (value === 100) {
        bar.style.background = "#27ae79";
    } else if (value > 0) {
        bar.style.background = "#1687d9";
    } else {
        bar.style.background = "#cbd5e1";
    }

    updateDashboard();
    saveData();
}

// THỐNG KÊ

function updateDashboard() {

    const inputs = document.querySelectorAll(".percent-input");

    let sum = 0;
    let completed = 0;

    inputs.forEach(input => {

        const value = Number(input.value) || 0;

        sum += value;

        if (value === 100) {
            completed++;
        }

    });

    const average = sum / inputs.length;

    document.getElementById("total").textContent = inputs.length;

    document.getElementById("completed").textContent = completed;

    document.getElementById("overall").textContent =
        average.toFixed(1) + "%";

    document.getElementById("totalBar").style.width =
        average + "%";
}

// LƯU DỮ LIỆU

function saveData() {

    const percentages = document.querySelectorAll(".percent-input");
    const notes = document.querySelectorAll(".note-input");

    const data = {
        percentages: [],
        notes: []
    };

    percentages.forEach(input => {
        data.percentages.push(input.value);
    });

    notes.forEach(input => {
        data.notes.push(input.value);
    });

    localStorage.setItem("keHoachDiaLi", JSON.stringify(data));

}

// TẢI DỮ LIỆU ĐÃ LƯU

function loadData() {

    const saved = localStorage.getItem("keHoachDiaLi");

    if (!saved) return;

    const data = JSON.parse(saved);

    const percentages = document.querySelectorAll(".percent-input");
    const notes = document.querySelectorAll(".note-input");

    percentages.forEach((input, i) => {

        input.value = data.percentages[i] || "";

        updateProgressDisplay(input);

    });

    notes.forEach((input, i) => {

        input.value = data.notes[i] || "";

    });

    updateDashboard();

}

// CẬP NHẬT THANH TIẾN ĐỘ KHI TẢI TRANG

function updateProgressDisplay(input) {

    let value = Number(input.value) || 0;

    const bar = input.closest("td").querySelector(".percent-fill");

    bar.style.width = value + "%";

    bar.style.background =
        value === 100 ? "#27ae79" :
        value > 0 ? "#1687d9" : "#cbd5e1";

}

// ĐẶT LẠI DỮ LIỆU

function resetData() {

    const confirmReset = confirm(
        "Bạn có chắc chắn muốn xóa toàn bộ tiến độ và ghi chú không?"
    );

    if (!confirmReset) return;

    localStorage.removeItem("keHoachDiaLi");

    document.querySelectorAll(".percent-input").forEach(input => {
        input.value = "";
        updateProgressDisplay(input);
    });

    document.querySelectorAll(".note-input").forEach(input => {
        input.value = "";
    });

    updateDashboard();

}

// TỰ ĐỘNG TẢI DỮ LIỆU KHI MỞ TRANG

loadData();

updateDashboard();

</script>

</body>
</html>
