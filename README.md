<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quản lý nhân viên</title>
    <style>
 
        * { box-sizing: border-box; font-family: 'Arial', sans-serif; }
        body { margin: 0; padding: 0; background-color: #f5f5f5; }
        .container { display: flex; min-height: 100vh; }
        .sidebar { width: 250px; background-color: #2c3e50; color: white; padding: 20px 0; }
        .sidebar-header { text-align: center; padding: 10px; border-bottom: 1px solid #34495e; }
        .sidebar-menu { list-style: none; padding: 0; }
        .sidebar-menu li a {
            display: block; padding: 12px 20px; color: #ecf0f1;
            text-decoration: none; transition: 0.3s;
        }
        .sidebar-menu li a:hover, .sidebar-menu li a.active { background-color: #34495e; }
        .main-content { flex: 1; padding: 20px; }
        .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
        .btn { padding: 8px 16px; border: none; border-radius: 4px; cursor: pointer; }
        .btn-primary { background-color: #3498db; color: white; }
        .employee-table { width: 100%; border-collapse: collapse; background-color: white; box-shadow: 0 2px 5px rgba(0,0,0,0.1);}
        .employee-table th, .employee-table td { padding: 12px 15px; text-align: left; border-bottom: 1px solid #ddd; }
        .employee-table th { background-color: #f8f9fa; font-weight: bold; }
        .employee-table tr:hover { background-color: #f5f5f5; }
        .action-btn { padding: 5px 10px; margin: 0 3px; border: none; border-radius: 3px; cursor: pointer; }
        .edit-btn { background-color: #f39c12; color: white; }
        .delete-btn { background-color: #e74c3c; color: white; }
        .tab-content { display: none; }
        .modal {
            display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100vw; height: 100vh;
            background: rgba(0,0,0,0.3); justify-content: center; align-items: center;
        }
        .modal-content {
            background: #fff; padding: 24px 32px; border-radius: 8px; min-width: 320px; min-height: 100px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.2); position: relative;
        }
        .modal-content h2 { margin-top: 0; }
        .modal-content label { display: block; margin-top: 10px; }
        .modal-content input { width: 100%; padding: 6px 8px; margin-top: 4px; }
        .modal-actions { margin-top: 18px; text-align: right; }
        .close-modal { position: absolute; top: 8px; right: 12px; background: none; border: none; font-size: 20px; cursor: pointer; }
    </style>

</head>
<body>
    <div class="container">
        <!-- Sidebar -->
        <div class="sidebar">
            <div class="sidebar-header">
                <h2>HR Management</h2>
            </div>
            <ul class="sidebar-menu">
                <li>
                    <a href="#" class="menu-item active" data-page="employees" id="employees-menu">Nhân viên</a>
                </li>
                <li>
                    <a href="#" class="menu-item" data-page="departments">Phòng ban</a>
                </li>
                <li>
                    <a href="#" class="menu-item" data-page="salary">Lương</a>
                </li>
                <li>
                    <a href="#" class="menu-item" data-page="report">Báo cáo</a>
                </li>
                <li>
                    <a href="#" class="menu-item" data-page="settings">Cài đặt</a>
                </li>
            </ul>
        </div>
<div id="salary-content" class="tab-content" style="display:none">
    <div class="header">
        <h1>Danh sách lương</h1>
        <button class="btn btn-primary" id="addSalaryBtn">Thêm khoản lương</button>
    </div>
    <table id="salaryTable" class="employee-table">
        <thead>
            <tr>
                <th>STT</th>
                <th>Tên tài khoản lương</th>
                <th>Phụ cấp</th>
                <th>Khấu trừ</th>
                <th>Ngày trả tiền</th>
                <th>Hành động</th>
            </tr>
        </thead>
        <tbody>
            <!-- Dữ liệu sẽ được render bằng JS -->
        </tbody>
    </table>
</div>
<!-- Modal Lương -->
<div class="modal" id="salaryModal">
    <div class="modal-content">
        <button class="close-modal" onclick="closeSalaryModal()">&times;</button>
        <h2>Thêm khoản lương</h2>
        <form id="salaryForm">
            <label>Tên tài khoản lương</label>
            <input type="text" id="salaryAccount" required>
            <label>Phụ cấp</label>
            <input type="number" id="salaryAllowance" required>
            <label>Khấu trừ</label>
            <input type="number" id="salaryDeduct" required>
            <label>Ngày trả tiền</label>
            <input type="text" id="salaryPayDate" required placeholder="dd/mm/yyyy">
            <div class="modal-actions">
                <button type="submit" class="btn btn-primary">Lưu</button>
                <button type="button" class="btn" onclick="closeSalaryModal()">Hủy</button>
            </div>
        </form>
    </div>
</div>
// Modal Cài đặt
<div id="settings-content" class="tab-content" style="display:none">
    <div class="header">
        <h1>Cài đặt hệ thống</h1>
    </div>
    <form id="settingsForm" style="max-width:400px;">
        <label for="companyName">Tên công ty</label>
        <input type="text" id="companyName" value="HR Management" required>
        <label for="companyEmail">Email công ty</label>
        <input type="email" id="companyEmail" value="hr@company.com" required>
        <label for="companyPhone">Số điện thoại</label>
        <input type="text" id="companyPhone" value="0123456789" required>
        <label for="companyAddress">Địa chỉ</label>
        <input type="text" id="companyAddress" value="123 Đường ABC, Quận 1, TP.HCM" required>
        <div class="modal-actions" style="margin-top:16px;">
            <button type="submit" class="btn btn-primary">Lưu thay đổi</button>
        </div>
    </form>
    <div id="settingsMessage" style="color:green;margin-top:10px;display:none;">Đã lưu cài đặt!</div>
</div>
<!-- Modal Báo cáo -->
<div id="report-content" class="tab-content" style="display:none">
    <div class="header">
        <h1>Danh sách báo cáo</h1>
        <button class="btn btn-primary" id="addReportBtn">Thêm báo cáo</button>
    </div>
    <table id="reportTable" class="employee-table">
        <thead>
            <tr>
                <th>STT</th>
                <th>Tên báo cáo</th>
                <th>Ngày tạo</th>
                <th>Người tạo</th>
                <th>Hành động</th>
            </tr>
        </thead>
        <tbody>
            <!-- Dữ liệu sẽ được render bằng JS -->
        </tbody>
    </table>
</div>
<!-- Modal Báo cáo -->
<div class="modal" id="reportModal">
    <div class="modal-content">
        <button class="close-modal" onclick="closeReportModal()">&times;</button>
        <h2>Thêm báo cáo</h2>
        <form id="reportForm">
            <label>Tên báo cáo</label>
            <input type="text" id="reportName" required>
            <label>Ngày tạo</label>
            <input type="text" id="reportDate" required placeholder="dd/mm/yyyy">
            <label>Người tạo</label>
            <input type="text" id="reportAuthor" required>
            <div class="modal-actions">
                <button type="submit" class="btn btn-primary">Lưu</button>
                <button type="button" class="btn" onclick="closeReportModal()">Hủy</button>
            </div>
        </form>
    </div>
</div>
           <!-- Tab Phòng ban -->
<div id="departments-content" class="tab-content" style="display:none">
    <div class="header">
        <h1>Danh sách phòng ban</h1>
        <button class="btn btn-primary" id="addDeptBtn">Thêm phòng ban</button>
    </div>
    <table id="deptTable" class="employee-table">
        <thead>
            <tr>
                <th>Tên phòng ban</th>
                <th>Quản lý phòng ban</th>
                <th>Hành động</th>
            </tr>
        </thead>
        <tbody>
            <!-- Dữ liệu sẽ được render bằng JS -->
        </tbody>
    </table>
</div>
<div class="modal" id="commonModal">
    <div class="modal-content">
        <button class="close-modal" onclick="closeCommonModal()">&times;</button>
        <h2 id="commonModalTitle">Thêm phòng ban</h2>
        <form id="commonForm">
            <label>Tên phòng ban</label>
            <input type="text" id="commonInput" required>
            <label>Quản lý phòng ban</label>
            <input type="text" id="managerInput" required>
            <div class="modal-actions">
                <button type="submit" class="btn btn-primary">Lưu</button>
                <button type="button" class="btn" onclick="closeCommonModal()">Hủy</button>
            </div>
        </form>
    </div>
</div>
       <!-- Main content -->
<div class="main-content">
    <div class="header">
        <h1>Danh sách nhân viên</h1>
        <button class="btn btn-primary" id="addEmployeeBtn">Thêm nhân viên</button>
    </div>
    <table id="employeeTable" class="employee-table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Họ tên</th>
                <th>Email</th>
                <th>Phòng ban</th>
                <th>Chức vụ</th>
                <th>Ngày vào làm</th>
                <th>Hành động</th>
            </tr>
        </thead>
        <tbody>
            <!-- Dữ liệu sẽ được render bằng JS -->
        </tbody>
    </table>
</div>
    
    <!-- Modal Thêm/Sửa nhân viên -->
    <div class="modal" id="employeeModal">
        <div class="modal-content">
            <button class="close-modal" onclick="closeModal()">&times;</button>
            <h2 id="modalTitle">Thêm nhân viên</h2>
            <form id="employeeForm">
                <label>ID</label>
                <input type="text" id="empId" required>
                <label>Họ tên</label>
                <input type="text" id="empName" required>
                <label>Email</label>
                <input type="email" id="empEmail" required>
                <label>Phòng ban</label>
                <input type="text" id="empDept" required>
                <label>Chức vụ</label>
                <input type="text" id="empRole" required>
                <label>Ngày vào làm</label>
                <input type="text" id="empDate" required placeholder="dd/mm/yyyy">
                <div class="modal-actions">
                    <button type="submit" class="btn btn-primary" id="saveBtn">Lưu</button>
                    <button type="button" class="btn" onclick="closeModal()">Hủy</button>
                </div>
            </form>
        </div>
    </div>
   

    <script>
        // --- Chuyển tab Lương ---
document.querySelectorAll('.menu-item').forEach(function(item) {
    item.addEventListener('click', function (e) {
        const page = this.getAttribute('data-page');
        document.getElementById('salary-content').style.display = (page === 'salary') ? '' : 'none';
    });
});

// --- Thêm khoản lương ---
document.getElementById('addSalaryBtn').onclick = function() {
    document.getElementById('salaryModal').style.display = 'flex';
    document.getElementById('salaryForm').reset();
    document.getElementById('salaryInput').focus();
};
function closeSalaryModal() {
    document.getElementById('salaryModal').style.display = 'none';
}
document.getElementById('salaryForm').onsubmit = function(e) {
    e.preventDefault();
    let value = document.getElementById('salaryInput').value.trim();
    if (!value) return;
    let ul = document.getElementById('salaryList');
    let li = document.createElement('li');
    li.innerHTML = value + ' <button onclick="removeSalary(this)">Xóa</button>';
    ul.appendChild(li);
    closeSalaryModal();
};
document.getElementById('salaryModal').addEventListener('click', function(e) {
    if (e.target === this) closeSalaryModal();
});
function removeSalary(btn) {
    btn.parentElement.remove();
}
        // --- Chuyển tab phòng ban ---
document.querySelectorAll('.menu-item').forEach(function(item) {
    item.addEventListener('click', function (e) {
        e.preventDefault();
        document.querySelectorAll('.menu-item').forEach(i => i.classList.remove('active'));
        this.classList.add('active');
        const page = this.getAttribute('data-page');
        document.querySelector('.main-content').style.display = (page === 'employees') ? '' : 'none';
        document.getElementById('departments-content').style.display = (page === 'departments') ? '' : 'none';
        // Ẩn các tab khác nếu có
        document.querySelectorAll('.tab-content').forEach(tab => {
            if(tab.id !== 'departments-content') tab.style.display = 'none';
        });
    });
});

// --- Thêm phòng ban ---
document.getElementById('addDeptBtn').onclick = function() {
    document.getElementById('commonModal').style.display = 'flex';
    document.getElementById('commonForm').reset();
    document.getElementById('commonInput').focus();
};
function closeCommonModal() {
    document.getElementById('commonModal').style.display = 'none';
}
document.getElementById('commonForm').onsubmit = function(e) {
    e.preventDefault();
    let value = document.getElementById('commonInput').value.trim();
    if (!value) return;
    let ul = document.getElementById('deptList');
    let li = document.createElement('li');
    li.innerHTML = value + ' <button onclick="removeDept(this)">Xóa</button>';
    ul.appendChild(li);
    closeCommonModal();
};
document.getElementById('commonModal').addEventListener('click', function(e) {
    if (e.target === this) closeCommonModal();
});
function removeDept(btn) {
    btn.parentElement.remove();
}
    // Chuyển đổi giữa các tab
document.querySelectorAll('.menu-item').forEach(item => {
    item.addEventListener('click', function (e) {
        e.preventDefault();
        // Bỏ active ở tất cả menu
        document.querySelectorAll('.menu-item').forEach(i => i.classList.remove('active'));
        this.classList.add('active');
        const page = this.getAttribute('data-page');
        // Hiện/ẩn main-content và các tab-content
        if (page === 'employees') {
            document.querySelector('.main-content').style.display = '';
        } else {
            document.querySelector('.main-content').style.display = 'none';
        }
        document.querySelectorAll('.tab-content').forEach(tab => {
            tab.style.display = (tab.id === page + '-content') ? 'block' : 'none';
        });
    });
});
        // Dữ liệu nhân viên mẫu
        let employees = [
            {
                id: 'NV001',
                name: 'Nguyễn Văn A',
                email: 'nva@company.com',
                dept: 'IT',
                role: 'Nhân viên',
                date: '15/05/2020'
            },
            {
                id: 'NV002',
                name: 'Trần Thị B',
                email: 'ttb@company.com',
                dept: 'HR',
                role: 'Trưởng phòng',
                date: '20/08/2019'
            },
            {
                id: 'NV003',
                name: 'Lê Văn C',
                email: 'lvc@company.com',
                dept: 'Kế toán',
                role: 'Kế toán viên',
                date: '01/01/2021'
            },
            {
                id: 'NV004',
                name: 'Phạm Thị D',
                email: 'ptd@company.com',
                dept: 'Kinh doanh',
                role: 'Nhân viên kinh doanh',
                date: '10/03/2022'
            },
            {
                id: 'NV005',
                name: 'Vũ Minh E',
                email: 'vme@company.com',
                dept: 'IT',
                role: 'Lập trình viên',
                date: '05/07/2023'
            }
        ];
let salaries = [
    { account: 'Nguyễn Văn A', allowance: 2000000, deduct: 500000, payDate: '30/07/2024' },
    { account: 'Trần Thị B', allowance: 1500000, deduct: 300000, payDate: '30/07/2024' },
    { account: 'Lê Văn C', allowance: 1800000, deduct: 400000, payDate: '30/07/2024' }
];

function renderSalaryList() {
    const tbody = document.querySelector('#salaryTable tbody');
    tbody.innerHTML = '';
    if (salaries.length === 0) {
        let row = tbody.insertRow();
        let cell = row.insertCell(0);
        cell.colSpan = 6;
        cell.innerText = 'Không có khoản lương nào';
        cell.style.textAlign = 'center';
        return;
    }
    salaries.forEach((item, idx) => {
        let row = tbody.insertRow();
        row.insertCell(0).innerText = idx + 1;
        row.insertCell(1).innerText = item.account;
        row.insertCell(2).innerText = item.allowance;
        row.insertCell(3).innerText = item.deduct;
        row.insertCell(4).innerText = item.payDate;
        let actionCell = row.insertCell(5);
        actionCell.innerHTML = `<button class="action-btn delete-btn" onclick="removeSalary(${idx})">Xóa</button>`;
    });
}

document.getElementById('addSalaryBtn').onclick = function() {
    document.getElementById('salaryModal').style.display = 'flex';
    document.getElementById('salaryForm').reset();
    document.getElementById('salaryAccount').focus();
};
function closeSalaryModal() {
    document.getElementById('salaryModal').style.display = 'none';
}
document.getElementById('salaryForm').onsubmit = function(e) {
    e.preventDefault();
    let account = document.getElementById('salaryAccount').value.trim();
    let allowance = document.getElementById('salaryAllowance').value.trim();
    let deduct = document.getElementById('salaryDeduct').value.trim();
    let payDate = document.getElementById('salaryPayDate').value.trim();
    if (!account || !allowance || !deduct || !payDate) return;
    salaries.push({ account, allowance, deduct, payDate });
    renderSalaryList();
    closeSalaryModal();
};
document.getElementById('salaryModal').addEventListener('click', function(e) {
    if (e.target === this) closeSalaryModal();
});
function removeSalary(idx) {
    if (confirm('Bạn có chắc muốn xóa khoản lương này?')) {
        salaries.splice(idx, 1);
        renderSalaryList();
    }
}
renderSalaryList();
// DOM Elements
const employeeTable = document.querySelector('#employeeTable tbody');
const addEmployeeBtn = document.getElementById('addEmployeeBtn');
const employeeModal = document.getElementById('employeeModal');
const employeeForm = document.getElementById('employeeForm');
const modalTitle = document.getElementById('modalTitle');
const empId = document.getElementById('empId');
const empName = document.getElementById('empName');
const empEmail = document.getElementById('empEmail');
const empDept = document.getElementById('empDept');
const empRole = document.getElementById('empRole');
const empDate = document.getElementById('empDate');
let editingIndex = null;
        // Hiển thị danh sách nhân viên
        function renderEmployeeList() {
            employeeTable.innerHTML = '';
            if (employees.length === 0) {
                let row = employeeTable.insertRow();
                let cell = row.insertCell(0);
                cell.colSpan = 7;
                cell.innerText = 'Không có nhân viên nào';
                cell.style.textAlign = 'center';
                return;
            }
            employees.forEach((emp, idx) => {
                let row = employeeTable.insertRow();
                row.insertCell(0).innerText = emp.id;
                row.insertCell(1).innerText = emp.name;
                row.insertCell(2).innerText = emp.email;
                row.insertCell(3).innerText = emp.dept;
                row.insertCell(4).innerText = emp.role;
                row.insertCell(5).innerText = emp.date;
                let actionCell = row.insertCell(6);
                actionCell.innerHTML = `
                    <button class="action-btn edit-btn">Sửa</button>
                    <button class="action-btn delete-btn">Xóa</button>
                `;
                // Sửa
                actionCell.querySelector('.edit-btn').onclick = function () {
                    openModal(idx);
                };
                // Xóa
                actionCell.querySelector('.delete-btn').onclick = function () {
                    if (confirm('Bạn có chắc muốn xóa nhân viên: ' + emp.name + '?')) {
                        employees.splice(idx, 1);
                        renderEmployeeList();
                    }
                };
            });
        }

        // Mở modal (thêm hoặc sửa)
        function openModal(index = null) {
            editingIndex = index;
            employeeForm.reset();
            empId.disabled = false;
            if (index === null) {
                modalTitle.innerText = 'Thêm nhân viên';
            } else {
                modalTitle.innerText = 'Sửa nhân viên';
                let emp = employees[index];
                empId.value = emp.id;
                empId.disabled = true;
                empName.value = emp.name;
                empEmail.value = emp.email;
                empDept.value = emp.dept;
                empRole.value = emp.role;
                empDate.value = emp.date;
            }
            employeeModal.style.display = 'flex';
        }

        // Đóng modal
        function closeModal() {
            employeeModal.style.display = 'none';
        }

        // Sự kiện mở modal thêm
        addEmployeeBtn.onclick = function () {
            openModal();
        };

        // Sự kiện đóng modal khi bấm nền tối
        employeeModal.addEventListener('click', function (e) {
            if (e.target === employeeModal) closeModal();
        });

        // Xử lý submit form
        employeeForm.onsubmit = function (e) {
            e.preventDefault();
            let id = empId.value.trim();
            let name = empName.value.trim();
            let email = empEmail.value.trim();
            let dept = empDept.value.trim();
            let role = empRole.value.trim();
            let date = empDate.value.trim();

            if (editingIndex === null) {
                // Thêm mới
                if (employees.some(emp => emp.id === id)) {
                    alert('ID đã tồn tại!');
                    return;
                }
                employees.push({ id, name, email, dept, role, date });
            } else {
                // Sửa
                employees[editingIndex] = { id, name, email, dept, role, date };
            }
            renderEmployeeList();
            closeModal();
        };

        // Khởi tạo
        renderEmployeeList();
        let reports = [
    { name: 'Báo cáo tháng 6', date: '01/07/2024', author: 'Nguyễn Văn A' },
    { name: 'Báo cáo quý 2', date: '05/07/2024', author: 'Trần Thị B' }
];

function renderReportList() {
    const tbody = document.querySelector('#reportTable tbody');
    tbody.innerHTML = '';
    if (reports.length === 0) {
        let row = tbody.insertRow();
        let cell = row.insertCell(0);
        cell.colSpan = 5;
        cell.innerText = 'Không có báo cáo nào';
        cell.style.textAlign = 'center';
        return;
    }
    reports.forEach((item, idx) => {
        let row = tbody.insertRow();
        row.insertCell(0).innerText = idx + 1;
        row.insertCell(1).innerText = item.name;
        row.insertCell(2).innerText = item.date;
        row.insertCell(3).innerText = item.author;
        let actionCell = row.insertCell(4);
        actionCell.innerHTML = `<button class="action-btn delete-btn" onclick="removeReport(${idx})">Xóa</button>`;
    });
}

document.getElementById('addReportBtn').onclick = function() {
    document.getElementById('reportModal').style.display = 'flex';
    document.getElementById('reportForm').reset();
    document.getElementById('reportName').focus();
};
function closeReportModal() {
    document.getElementById('reportModal').style.display = 'none';
}
document.getElementById('reportForm').onsubmit = function(e) {
    e.preventDefault();
    let name = document.getElementById('reportName').value.trim();
    let date = document.getElementById('reportDate').value.trim();
    let author = document.getElementById('reportAuthor').value.trim();
    if (!name || !date || !author) return;
    reports.push({ name, date, author });
    renderReportList();
    closeReportModal();
};
document.getElementById('reportModal').addEventListener('click', function(e) {
    if (e.target === this) closeReportModal();
});
function removeReport(idx) {
    if (confirm('Bạn có chắc muốn xóa báo cáo này?')) {
        reports.splice(idx, 1);
        renderReportList();
    }
}
renderReportList(); 
    // Cài đặt
document.getElementById('settingsForm').onsubmit = function(e) {
    e.preventDefault();
    // Hiển thị thông báo đã lưu
    document.getElementById('settingsMessage').style.display = 'block';
    // Đổi tên công ty trên sidebar
    document.querySelector('.sidebar-header h2').innerText = document.getElementById('companyName').value;
    setTimeout(() => {
        document.getElementById('settingsMessage').style.display = 'none';
    }, 2000);
};
// Dữ liệu mẫu phòng ban
let departments = [
    { name: 'IT', manager: 'Nguyễn Văn A' },
    { name: 'HR', manager: 'Trần Thị B' },
    { name: 'Kế toán', manager: 'Lê Văn C' },
    { name: 'Kinh doanh', manager: 'Phạm Thị D' }
];

// Hiển thị danh sách phòng ban
function renderDeptList() {
    const tbody = document.querySelector('#deptTable tbody');
    tbody.innerHTML = '';
    if (departments.length === 0) {
        let row = tbody.insertRow();
        let cell = row.insertCell(0);
        cell.colSpan = 3;
        cell.innerText = 'Không có phòng ban nào';
        cell.style.textAlign = 'center';
        return;
    }
    departments.forEach((item, idx) => {
        let row = tbody.insertRow();
        row.insertCell(0).innerText = item.name;
        row.insertCell(1).innerText = item.manager;
        let actionCell = row.insertCell(2);
        actionCell.innerHTML = `<button class="action-btn delete-btn" onclick="removeDept(${idx})">Xóa</button>`;
    });
}

// Sự kiện mở modal thêm phòng ban
document.getElementById('addDeptBtn').onclick = function() {
    document.getElementById('commonModal').style.display = 'flex';
    document.getElementById('commonForm').reset();
    document.getElementById('commonInput').focus();
};
function closeCommonModal() {
    document.getElementById('commonModal').style.display = 'none';
}
document.getElementById('commonForm').onsubmit = function(e) {
    e.preventDefault();
    let name = document.getElementById('commonInput').value.trim();
    let manager = document.getElementById('managerInput').value.trim();
    if (!name || !manager) return;
    departments.push({ name, manager });
    renderDeptList();
    closeCommonModal();
};
document.getElementById('commonModal').addEventListener('click', function(e) {
    if (e.target === this) closeCommonModal();
});
function removeDept(idx) {
    if (confirm('Bạn có chắc muốn xóa phòng ban này?')) {
        departments.splice(idx, 1);
        renderDeptList();
    }
}
renderDeptList();
    </script>
</body>
</html>
