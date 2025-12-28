# Class-County
Classic class point countings
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quản Lý Điểm Học Sinh</title>
    <style>
        /* CSS: Phần này làm cho giao diện đẹp và gọn gàng */
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #eef2f3; display: flex; justify-content: center; padding: 20px; }
        .container { background: white; padding: 25px; border-radius: 15px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 100%; max-width: 450px; }
        h2 { text-align: center; color: #2c3e50; margin-bottom: 20px; }
        .input-group { display: flex; gap: 8px; margin-bottom: 20px; }
        input { flex: 1; padding: 12px; border: 2px solid #ddd; border-radius: 8px; outline: none; transition: border 0.3s; }
        input:focus { border-color: #3498db; }
        button#add-btn { padding: 10px 20px; background: #2ecc71; color: white; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; }
        button#add-btn:hover { background: #27ae60; }
        .student-list { list-style: none; padding: 0; }
        .student-item { display: flex; justify-content: space-between; align-items: center; padding: 12px; border-bottom: 1px solid #f1f1f1; animation: fadeIn 0.3s ease; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .student-info { font-size: 1.1rem; color: #34495e; font-weight: 500; }
        .controls { display: flex; gap: 10px; align-items: center; }
        .btn-score { width: 35px; height: 35px; border: none; border-radius: 50%; cursor: pointer; font-size: 18px; color: white; transition: transform 0.1s; }
        .btn-score:active { transform: scale(0.9); }
        .minus { background: #e74c3c; }
        .plus { background: #3498db; }
        .score { font-size: 1.2rem; font-weight: bold; min-width: 40px; text-align: center; color: #2c3e50; }
        .delete-btn { color: #ccc; cursor: pointer; font-size: 12px; margin-left: 10px; border: none; background: none; }
        .delete-btn:hover { color: #e74c3c; }
    </style>
</head>
<body>

<div class="container">
    <h2>Sổ Tích Điểm Online</h2>
    
    <div class="input-group">
        <input type="text" id="studentName" placeholder="Nhập tên học sinh mới...">
        <button id="add-btn" onclick="addStudent()">Thêm</button>
    </div>

    <ul id="studentList" class="student-list">
        </ul>
</div>

<script>
    // JAVASCRIPT: Phần xử lý logic lưu trữ và cộng trừ điểm
    let students = JSON.parse(localStorage.getItem('studentData')) || [];

    function renderStudents() {
        const list = document.getElementById('studentList');
        list.innerHTML = '';
        
        // Sắp xếp theo điểm cao nhất lên đầu (tùy chọn)
        // students.sort((a, b) => b.score - a.score);

        students.forEach((student, index) => {
            const li = document.createElement('li');
            li.className = 'student-item';
            li.innerHTML = `
                <div class="student-info">
                    ${student.name}
                    <button class="delete-btn" onclick="deleteStudent(${index})">Xóa</button>
                </div>
                <div class="controls">
                    <button class="btn-score minus" onclick="updateScore(${index}, -1)">-</button>
                    <span class="score">${student.score}</span>
                    <button class="btn-score plus" onclick="updateScore(${index}, 1)">+</button>
                </div>
            `;
            list.appendChild(li);
        });
        // Lưu vào bộ nhớ trình duyệt để không bị mất khi load lại trang
        localStorage.setItem('studentData', JSON.stringify(students));
    }

    function addStudent() {
        const input = document.getElementById('studentName');
        const name = input.value.trim();
        if (name !== "") {
            students.push({ name: name, score: 0 });
            input.value = "";
            renderStudents();
        }
    }

    function updateScore(index, change) {
        students[index].score += change;
        renderStudents();
    }

    function deleteStudent(index) {
        if(confirm('Bạn có chắc muốn xóa học sinh này?')) {
            students.splice(index, 1);
            renderStudents();
        }
    }

    // Lắng nghe phím Enter để thêm học sinh cho nhanh
    document.getElementById('studentName').addEventListener('keypress', function (e) {
        if (e.key === 'Enter') addStudent();
    });

    // Chạy lần đầu khi mở trang
    renderStudents();
</script>

</body>
</html>
