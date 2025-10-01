<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>School Management & Financial Software GUI</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">

    <!-- jsPDF CDN Link -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

    <style>
        /* General Styles */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            display: flex;
            min-height: 100vh;
            background-color: #f0f2f5;
            overflow: hidden;
        }

        /* Navigation Menu Styles */
        .navigation-menu {
            width: 250px;
            background: linear-gradient(to bottom, #2c3e50, #1a242f);
            color: white;
            box-shadow: 4px 0 10px rgba(0, 0, 0, 0.3);
            transition: width 0.3s ease-in-out;
            position: fixed;
            top: 0;
            left: 0;
            bottom: 0;
            z-index: 900;
            overflow-x: hidden;
            padding-top: 10px;
        }

        .navigation-menu.closed {
            width: 70px;
        }

        .menu-toggle-arrow {
            position: absolute;
            top: 50%;
            right: -15px;
            transform: translateY(-50%);
            background-color: #4CAF50;
            color: white;
            border: none;
            padding: 8px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 18px;
            line-height: 1;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
            transition: transform 0.3s ease-in-out;
            z-index: 1001;
        }

        .navigation-menu.closed .menu-toggle-arrow i {
            transform: rotate(0deg);
        }
        .navigation-menu:not(.closed) .menu-toggle-arrow i {
            transform: rotate(180deg);
        }

        .navigation-menu ul {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .navigation-menu ul li a {
            display: flex;
            align-items: center;
            padding: 15px 20px;
            color: white;
            text-decoration: none;
            transition: background-color 0.2s ease-in-out, padding-left 0.2s ease-in-out;
            position: relative;
            overflow: hidden;
            white-space: nowrap;
        }

        .navigation-menu ul li a:hover {
            background-color: #34495e;
            padding-left: 25px;
            box-shadow: inset 3px 0 0 #4CAF50;
        }

        .navigation-menu ul li a i {
            margin-right: 15px;
            font-size: 20px;
            min-width: 25px;
        }

        .navigation-menu.closed ul li a .menu-text {
            display: none;
        }

        /* Workplace Styles */
        .workplace {
            flex-grow: 1;
            padding: 20px;
            margin-left: 250px;
            transition: margin-left 0.3s ease-in-out;
            background-color: #f9fbfd;
            box-sizing: border-box;
            overflow-y: auto;
        }

        .workplace.shifted {
            margin-left: 70px;
        }

        .workplace h1 {
            color: #333;
            margin-bottom: 20px;
        }

        .card-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .card {
            background-color: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            text-align: center;
        }
        .card h3 {
            color: #4CAF50;
            margin-top: 0;
        }
        .card p {
            font-size: 2em;
            font-weight: bold;
            color: #333;
        }

        .module-content {
            background-color: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            min-height: 400px;
            display: none;
        }

        .module-content.active {
            display: block;
        }

        #dashboard-content.active {
            display: block;
        }

        /* Form Specific Styles */
        .gr-form, .profile-form {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        .gr-form .form-group, .profile-form .form-group {
            margin-bottom: 5px;
        }
        .gr-form label, .profile-form label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            color: #555;
        }
        .gr-form input[type="text"],
        .gr-form input[type="date"],
        .gr-form input[type="email"],
        .gr-form select,
        .gr-form textarea,
        .profile-form input[type="text"],
        .profile-form input[type="date"],
        .profile-form input[type="file"],
        .profile-form input[type="email"],
        .profile-form select,
        .profile-form textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            box-sizing: border-box;
            font-size: 16px;
        }
        .gr-form textarea, .profile-form textarea {
            resize: vertical;
            min-height: 80px;
        }
        .gr-form .full-width, .profile-form .full-width {
            grid-column: 1 / -1;
        }
        .gr-form button, .profile-form button {
            background-color: #4CAF50;
            color: white;
            padding: 12px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 18px;
            transition: background-color 0.2s ease-in-out;
            grid-column: 1 / -1;
            margin-top: 20px;
        }
        .gr-form button:hover, .profile-form button:hover {
            background-color: #45a049;
        }

        /* Scrollbar for forms */
        #students-gr-register-content, #students-profiles-content, #teachers-profile-content, #staff-salary-content, #transportation-content, #books-stationery-content, #construction-content, #furniture-content, #vendor-payments-content {
            max-height: calc(100vh - 150px);
            overflow-y: auto;
            padding-right: 15px;
            box-sizing: border-box;
        }

        /* Image upload preview */
        .image-upload-preview {
            width: 100px;
            height: 100px;
            border: 1px dashed #ccc;
            border-radius: 4px;
            display: flex;
            justify-content: center;
            align-items: center;
            margin-top: 10px;
            overflow: hidden;
            background-color: #f9f9f9;
        }
        .image-upload-preview img {
            max-width: 100%;
            max-height: 100%;
            object-fit: cover;
        }

        /* List View Styles */
        .list-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .add-new-button {
            background-color: #4CAF50;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: background-color 0.2s ease-in-out;
        }
        .add-new-button:hover {
            background-color: #45a049;
        }

        .list-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        .list-table th, .list-table td {
            border: 1px solid #eee;
            padding: 12px 15px;
            text-align: left;
        }
        .list-table th {
            background-color: #f2f2f2;
            font-weight: bold;
            color: #333;
        }
        .list-table tr:nth-child(even) {
            background-color: #f9f9f9;
        }
        .list-table tr:hover {
            background-color: #f1f1f1;
        }

        .list-actions button {
            padding: 6px 10px;
            margin-right: 5px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 14px;
            transition: background-color 0.2s ease-in-out;
        }
        .list-actions .btn-download { background-color: #007bff; color: white; }
        .list-actions .btn-download:hover { background-color: #0056b3; }
        .list-actions .btn-edit { background-color: #ffc107; color: #333; }
        .list-actions .btn-edit:hover { background-color: #e0a800; }
        .list-actions .btn-delete { background-color: #dc3545; color: white; }
        .list-actions .btn-delete:hover { background-color: #c82333; }

        /* Styles for form subsections */
        .profile-form h3 {
            grid-column: 1 / -1;
            border-bottom: 2px solid #4CAF50;
            padding-bottom: 5px;
            margin-top: 20px;
            color: #333;
        }
        .profile-form .radio-group, .profile-form .checkbox-group {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            align-items: center;
        }
        .profile-form .radio-group label, .profile-form .checkbox-group label {
            font-weight: normal;
            margin-right: 15px;
        }
         .profile-form .checkbox-group input {
            margin-right: 5px;
        }
        .form-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        .form-table th, .form-table td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }
        .form-table th {
            background-color: #f7f7f7;
        }
        .form-table input[type="text"] {
            width: 100%;
            padding: 5px;
            font-size: 14px;
            box-sizing: border-box;
        }
        .form-table input[type="checkbox"] {
            margin-right: 10px;
        }

    </style>
</head>
<body>

    <nav class="navigation-menu" id="navigationMenu">
        <button class="menu-toggle-arrow" id="menuToggleArrow">
            <i class="fas fa-chevron-left"></i>
        </button>
        <ul>
            <li><a href="#" data-module="dashboard"><i class="fas fa-tachometer-alt"></i> <span class="menu-text">Dashboard</span></a></li>
            <li><a href="#" data-module="students-gr-register"><i class="fas fa-id-card"></i> <span class="menu-text">Students GR Register</span></a></li>
            <li><a href="#" data-module="students-profiles"><i class="fas fa-user-graduate"></i> <span class="menu-text">Students Profiles</span></a></li>
            <li><a href="#" data-module="teachers-profile"><i class="fas fa-chalkboard-teacher"></i> <span class="menu-text">Teachers Profile</span></a></li>
            <li><a href="#" data-module="staff-salary"><i class="fas fa-users-cog"></i> <span class="menu-text">Staff Salary Mgmt</span></a></li>
            <li><a href="#" data-module="transportation"><i class="fas fa-bus"></i> <span class="menu-text">Transportation Mgmt</span></a></li>
            <li><a href="#" data-module="books-stationery"><i class="fas fa-book-open"></i> <span class="menu-text">Books & Stationery</span></a></li>
            <li><a href="#" data-module="construction"><i class="fas fa-hard-hat"></i> <span class="menu-text">Construction Payments</span></a></li>
            <li><a href="#" data-module="furniture"><i class="fas fa-chair"></i> <span class="menu-text">Furniture Management</span></a></li>
            <li><a href="#" data-module="vendor-payments"><i class="fas fa-handshake"></i> <span class="menu-text">Vendor Payments</span></a></li>
            <li><a href="#" data-module="daily-expenses"><i class="fas fa-cash-register"></i> <span class="menu-text">Daily Expenses</span></a></li>
            <li><a href="#" data-module="reports-dashboards"><i class="fas fa-chart-line"></i> <span class="menu-text">Reports & Dashboards</span></a></li>
            <li><a href="#" data-module="user-role"><i class="fas fa-user-shield"></i> <span class="menu-text">User & Role Mgmt</span></a></li>
        </ul>
    </nav>

    <div class="workplace" id="workplace">
        <h1 id="workplace-title">Dashboard</h1>

        <!-- Dashboard Content -->
        <div id="dashboard-content" class="module-content active">
             <p>Welcome to your School Financial Dashboard. Here's a quick overview:</p>
            <div class="card-container">
                <div class="card"><h3>Total Expenses This Month</h3><p>PKR 1,50,000</p></div>
                <div class="card"><h3>Pending Vendor Payments</h3><p>PKR 75,000</p></div>
                <div class="card"><h3>Staff Salaries Due</h3><p>PKR 80,000</p></div>
                <div class="card"><h3>Available Cash</h3><p>PKR 5,00,000</p></div>
            </div>
            <h2 style="margin-top: 40px;">Financial News & Alerts</h2>
            <p>This area can display important financial updates, alerts, or summaries.</p>
        </div>

        <!-- Students GR Register Content -->
        <div id="students-gr-register-content" class="module-content">
            <div id="gr-list-view">
                <div class="list-header">
                    <h2>Students General Register Records</h2>
                    <button class="add-new-button" id="addNewGR"><i class="fas fa-plus"></i> Add New Student</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>GR No.</th><th>Student Name</th><th>Father's Name</th><th>Class Admitted</th><th>Admission Date</th><th>Actions</th></tr></thead>
                    <tbody id="gr-records-tbody"></tbody>
                </table>
            </div>
            <div id="gr-form-view" style="display: none;">
                <h2>Student General Register Form</h2>
                <form class="gr-form" id="gr-register-form">
                    <input type="hidden" id="gr-record-id" name="id">
                    <div class="form-group"><label for="gr-no">General Register No.</label><input type="text" id="gr-no" name="gr_no" required></div>
                    <div class="form-group"><label for="phase">Phase</label>
                        <select id="phase" name="phase">
                            <option value="">-- Select Phase --</option>
                            <option value="1">Phase 1</option>
                            <option value="2">Phase 2</option>
                            <option value="3">Phase 3</option>
                            <option value="4">Phase 4</option>
                            <option value="5">Phase 5</option>
                            <option value="6">Phase 6</option>
                        </select>
                    </div>
                    <div class="form-group full-width"><label for="student-father-name">Name of Student with Father Name</label><input type="text" id="student-father-name" name="student_father_name" required></div>
                    <div class="form-group"><label for="place-of-birth">Place of Birth</label><input type="text" id="place-of-birth" name="place_of_birth"></div>
                    <div class="form-group"><label for="dob">Date of Birth</label><input type="date" id="dob" name="date_of_birth"></div>
                    <div class="form-group full-width"><label for="dob-in-words">Date of Birth in Words</label><input type="text" id="dob-in-words" name="dob_in_words" placeholder="e.g., Twenty-first May Two Thousand Ten"></div>
                    <div class="form-group"><label for="caste">Caste</label><input type="text" id="caste" name="caste"></div>
                    <div class="form-group"><label for="religion">Religion</label><input type="text" id="religion" name="religion"></div>
                    <div class="form-group full-width"><label for="previous-school">From which school came</label><input type="text" id="previous-school" name="previous_school"></div>
                    <div class="form-group"><label for="admitted-class">In which Class Admitted</label>
                        <select id="admitted-class" name="admitted_class" required>
                            <option value="">-- Select Class --</option>
                            <option value="Nursery">Nursery</option>
                            <option value="KG">Kindergarten (KG)</option>
                            <option value="Class 1">Class 1</option>
                            <option value="Class 2">Class 2</option>
                            <option value="Class 3">Class 3</option>
                            <option value="Class 4">Class 4</option>
                            <option value="Class 5">Class 5</option>
                            <option value="Class 6">Class 6</option>
                            <option value="Class 7">Class 7</option>
                            <option value="Class 8">Class 8</option>
                            <option value="Class 9">Class 9</option>
                            <option value="Class 10">Class 10</option>
                        </select>
                    </div>
                    <div class="form-group"><label for="admission-date">Date of Admission</label><input type="date" id="admission-date" name="admission_date" required></div>
                    <div class="form-group"><label for="bringing-gr-no">G.R. No. in case of bringing (Optional)</label><input type="text" id="bringing-gr-no" name="bringing_gr_no"></div>
                    <div class="form-group"><label for="leaving-date">Date of School Leaving (Optional)</label><input type="date" id="leaving-date" name="leaving_date"></div>
                    <div class="form-group"><label for="leaving-class">Class at Time of Leaving (Optional)</label>
                        <select id="leaving-class" name="leaving_class">
                            <option value="">-- Select Class --</option>
                            <option value="Nursery">Nursery</option>
                            <option value="KG">Kindergarten (KG)</option>
                            <option value="Class 1">Class 1</option>
                            <option value="Class 2">Class 2</option>
                            <option value="Class 3">Class 3</option>
                            <option value="Class 4">Class 4</option>
                            <option value="Class 5">Class 5</option>
                            <option value="Class 6">Class 6</option>
                            <option value="Class 7">Class 7</option>
                            <option value="Class 8">Class 8</option>
                            <option value="Class 9">Class 9</option>
                            <option value="Class 10">Class 10</option>
                        </select>
                    </div>
                    <div class="form-group full-width"><label for="leaving-reason">Reason for School Leaving (Optional)</label><textarea id="leaving-reason" name="leaving_reason"></textarea></div>
                    <div class="form-group full-width"><label for="remarks">Remarks (Optional)</label><textarea id="remarks" name="remarks"></textarea></div>
                    <button type="submit">Save Student Record</button>
                </form>
            </div>
        </div>

        <!-- Students Profiles Content -->
<div id="students-profiles-content" class="module-content">
    <div id="profile-list-view">
        <div class="list-header">
            <h2>Student Profile Records</h2>
            <button class="add-new-button" id="addNewProfile"><i class="fas fa-plus"></i> Add New Student Profile</button>
        </div>
        <table class="list-table">
            <thead><tr><th>School Code</th><th>Student Name</th><th>Father's Name</th><th>Current Class</th><th>Actions</th></tr></thead>
            <tbody id="profiles-tbody"></tbody>
        </table>
    </div>
    <div id="profile-form-view" style="display: none;">
        <h2>Student Profile Form</h2>
        <form class="profile-form" id="student-profile-form">
            <input type="hidden" id="profile-record-id" name="id">
            <div class="form-group"><label for="school-code">School Code</label><input type="text" id="school-code" name="school_code" required></div>
            <div class="form-group"><label for="school-name">School Name</label><input type="text" id="school-name" name="school_name" required></div>
            <div class="form-group"><label for="phase">Phase</label>
                <select id="phase" name="phase">
                    <option value="">-- Select Phase --</option>
                    <option value="1">Phase 1</option>
                    <option value="2">Phase 2</option>
                    <option value="3">Phase 3</option>
                    <option value="4">Phase 4</option>
                    <option value="5">Phase 5</option>
                    <option value="6">Phase 6</option>
                </select>
            </div>
            <div class="form-group"><label for="district">District</label><input type="text" id="district" name="district"></div>
            <div class="form-group"><label for="taluka">Taluka</label><input type="text" id="taluka" name="taluka"></div>
            <div class="form-group"><label for="uc">Union Council (UC)</label><input type="text" id="uc" name="uc"></div>
            <div class="form-group"><label for="village">Village</label><input type="text" id="village" name="village"></div>
            <div class="form-group full-width"><h3>Student Basic Information</h3></div>
            <div class="form-group"><label for="student-pic">Student's Picture</label><input type="file" id="student-pic" name="student_picture" accept="image/*"><div class="image-upload-preview" id="student-pic-preview"><span>No Image</span></div></div>
            <div class="form-group"><label for="student-name-profile">Name of Student</label><input type="text" id="student-name-profile" name="student_name_profile" required></div>
            <div class="form-group"><label for="father-name-profile">Father's Name</label><input type="text" id="father-name-profile" name="father_name_profile" required></div>
            <div class="form-group"><label for="father-cnic">Father's/Guardian's CNIC</label><input type="text" id="father-cnic" name="father_cnic" placeholder="e.g., XXXXX-XXXXXXX-X"></div>
            <div class="form-group"><label for="religion-profile">Religion</label><input type="text" id="religion-profile" name="religion_profile"></div>
            <div class="form-group"><label for="gender">Gender</label><select id="gender" name="gender" required><option value="">-- Select Gender --</option><option value="Male">Male</option><option value="Female">Female</option></select></div>
            <div class="form-group"><label for="dob-profile">Date of Birth</label><input type="date" id="dob-profile" name="dob_profile"></div>
            <div class="form-group full-width"><label for="home-address">Home Address</label><textarea id="home-address" name="home_address"></textarea></div>
            <div class="form-group"><label for="current-class">Current Class</label>
                <select id="current-class" name="current_class" required>
                    <option value="">-- Select Class --</option>
                    <option value="Nursery">Nursery</option>
                    <option value="KG">Kindergarten (KG)</option>
                    <option value="Class 1">Class 1</option>
                    <option value="Class 2">Class 2</option>
                    <option value="Class 3">Class 3</option>
                    <option value="Class 4">Class 4</option>
                    <option value="Class 5">Class 5</option>
                    <option value="Class 6">Class 6</option>
                    <option value="Class 7">Class 7</option>
                    <option value="Class 8">Class 8</option>
                    <option value="Class 9">Class 9</option>
                    <option value="Class 10">Class 10</option>
                </select>
            </div>
            <div class="form-group"><label for="admission-date-profile">Date of Admission</label><input type="date" id="admission-date-profile" name="admission_date_profile" required></div>
            <div class="form-group"><label for="class-admitted-profile">Class in which Admitted</label>
                <select id="class-admitted-profile" name="class_admitted_profile" required>
                    <option value="">-- Select Class --</option>
                    <option value="Nursery">Nursery</option>
                    <option value="KG">Kindergarten (KG)</option>
                    <option value="Class 1">Class 1</option>
                    <option value="Class 2">Class 2</option>
                    <option value="Class 3">Class 3</option>
                    <option value="Class 4">Class 4</option>
                    <option value="Class 5">Class 5</option>
                    <option value="Class 6">Class 6</option>
                    <option value="Class 7">Class 7</option>
                    <option value="Class 8">Class 8</option>
                    <option value="Class 9">Class 9</option>
                    <option value="Class 10">Class 10</option>
                </select>
            </div>
            <div class="form-group full-width"><label for="recent-school-name">Most Recent School Name</label><input type="text" id="recent-school-name" name="recent_school_name"></div>
            <div class="form-group"><label for="parents-contact">Parents Contact</label><input type="text" id="parents-contact" name="parents_contact" placeholder="e.g., 03XX-XXXXXXX"></div>
            <div class="form-group"><label for="alternate-contact">Alternate Contact</label><input type="text" id="alternate-contact" name="alternate_contact" placeholder="e.g., 03XX-XXXXXXX"></div>
            <div class="form-group"><label for="date-submission">Date Of Submission</label><input type="date" id="date-submission" name="date_submission" required></div>
            <button type="submit">Save Student Profile</button>
        </form>
    </div>
</div>
        <!-- Teachers Profile Content -->
        <div id="teachers-profile-content" class="module-content">
            <div id="teacher-list-view">
                <div class="list-header">
                    <h2>Teacher Profile Records</h2>
                    <button class="add-new-button" id="addNewTeacher"><i class="fas fa-plus"></i> Add New Teacher Profile</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Teacher Name</th><th>CNIC</th><th>Designation</th><th>Contact</th><th>Actions</th></tr></thead>
                    <tbody id="teachers-tbody"></tbody>
                </table>
            </div>
            <div id="teacher-form-view" style="display: none;">
                <h2>Teacher Profile Form</h2>
                <form class="profile-form" id="teacher-profile-form">
                    <input type="hidden" id="teacher-record-id" name="id">
                    <h3>1. SCHOOL INFORMATION</h3>
                    <div class="form-group"><label for="teacher-school-code">School Code</label><input type="text" id="teacher-school-code" name="school_code"></div>
                    <div class="form-group"><label for="teacher-school-name">School Name</label><input type="text" id="teacher-school-name" name="school_name"></div>
                    <div class="form-group full-width"><label>School Category</label><div class="radio-group"><input type="radio" id="cat-primary" name="school_category" value="Primary"><label for="cat-primary">Primary</label><input type="radio" id="cat-elementary" name="school_category" value="Elementary"><label for="cat-elementary">Elementary</label><input type="radio" id="cat-middle" name="school_category" value="Middle"><label for="cat-middle">Middle</label><input type="radio" id="cat-secondary" name="school_category" value="Secondary"><label for="cat-secondary">Secondary</label></div></div>
                    <div class="form-group"><label for="school-operator-name">Name of School Operator</label><input type="text" id="school-operator-name" name="school_operator_name"></div>
                    <div class="form-group"><label for="teacher-district">District</label><input type="text" id="teacher-district" name="district"></div>
                    <div class="form-group"><label for="teacher-phase">Phase</label><input type="text" id="teacher-phase" name="phase"></div>
                    <div class="form-group"><label>Shift</label><div class="radio-group"><input type="radio" id="shift-morning" name="shift" value="Morning"><label for="shift-morning">Morning</label><input type="radio" id="shift-evening" name="shift" value="Evening"><label for="shift-evening">Evening</label></div></div>
                    <div class="form-group"><label for="teacher-taluka">Taluka</label><input type="text" id="teacher-taluka" name="taluka"></div>
                    <div class="form-group"><label for="teacher-uc">UC</label><input type="text" id="teacher-uc" name="uc"></div>
                    <div class="form-group"><label for="teacher-village">Village</label><input type="text" id="teacher-village" name="village"></div>
                    <div class="form-group"><label for="nearby-place">Nearby famous place</label><input type="text" id="nearby-place" name="nearby_place"></div>

                    <h3>2. BASIC INFORMATION</h3>
                    <div class="form-group"><label for="teacher-name">Name of Teacher</label><input type="text" id="teacher-name" name="teacher_name"></div>
                    <div class="form-group"><label for="teacher-father-name">Father/Husband Name</label><input type="text" id="teacher-father-name" name="father_husband_name"></div>
                    <div class="form-group"><label for="teacher-cnic">CNIC Number</label><input type="text" id="teacher-cnic" name="cnic"></div>
                    <div class="form-group"><label for="teacher-religion">Religion</label><input type="text" id="teacher-religion" name="religion"></div>
                    <div class="form-group"><label>Gender</label><div class="radio-group"><input type="radio" id="gender-male" name="gender" value="Male"><label for="gender-male">Male</label><input type="radio" id="gender-female" name="gender" value="Female"><label for="gender-female">Female</label></div></div>
                    <div class="form-group"><label for="teacher-dob">Date of Birth</label><input type="date" id="teacher-dob" name="dob"></div>
                    <div class="form-group"><label>Marital Status</label><div class="radio-group"><input type="radio" id="marital-single" name="marital_status" value="Single"><label for="marital-single">Single</label><input type="radio" id="marital-married" name="marital_status" value="Married"><label for="marital-married">Married</label><input type="radio" id="marital-other" name="marital_status" value="Other"><label for="marital-other">Other</label></div></div>
                    <div class="form-group"><label for="date-joining">Date of Joining</label><input type="date" id="date-joining" name="date_joining"></div>
                    <div class="form-group full-width"><label>Designation</label><div class="radio-group"><input type="radio" id="des-head" name="designation" value="Head Teacher"><label for="des-head">Head Teacher</label><input type="radio" id="des-teacher" name="designation" value="Teacher"><label for="des-teacher">Teacher</label><input type="radio" id="des-assist" name="designation" value="Assistant Teacher"><label for="des-assist">Assistant Teacher</label><input type="radio" id="des-it" name="designation" value="I.T Teacher"><label for="des-it">I.T Teacher</label></div></div>
                    <div class="form-group full-width"><label>Qualification</label><div class="checkbox-group"><label><input type="checkbox" name="qualification" value="Matric">Matric</label><label><input type="checkbox" name="qualification" value="Inter">Inter</label><label><input type="checkbox" name="qualification" value="BA/BSc/BCom">B.A / B.Sc / B.Com</label><label><input type="checkbox" name="qualification" value="MA/MSc/MCom">M.A / M.Sc / M.Com</label></div></div>
                    <div class="form-group full-width"><label for="specialization">Specialization (Subject)</label><input type="text" id="specialization" name="specialization"></div>
                    <div class="form-group full-width"><label>Professional Qualification</label><div class="checkbox-group"><label><input type="checkbox" name="prof_qualification" value="PT">PT</label><label><input type="checkbox" name="prof_qualification" value="CT">CT</label><label><input type="checkbox" name="prof_qualification" value="B.Ed.">B.Ed.</label><label><input type="checkbox" name="prof_qualification" value="M.Ed.">M.Ed.</label><label>Other: <input type="text" name="prof_qualification_other" style="width: 150px;"></label></div></div>
                    <div class="form-group"><label for="teaching-experience">Total Teaching Experience (Years)</label><input type="text" id="teaching-experience" name="teaching_experience"></div>
                    <div class="form-group"><label>SEF Training Attended</label><div class="radio-group"><input type="radio" id="sef-yes" name="sef_training" value="Yes"><label for="sef-yes">Yes</label><input type="radio" id="sef-no" name="sef_training" value="No"><label for="sef-no">No</label></div></div>
                    <div class="form-group"><label for="starting-salary">Starting Salary</label><input type="text" id="starting-salary" name="starting_salary"></div>
                    <div class="form-group"><label for="current-salary">Current Salary</label><input type="text" id="current-salary" name="current_salary"></div>

                    <div class="form-group full-width">
                        <label>Subject Expertise</label>
                        <div class="checkbox-group" style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 5px;">
                            <label><input type="checkbox" name="expertise" value="ECE">ECE - subjects</label>
                            <label><input type="checkbox" name="expertise" value="English">English</label>
                            <label><input type="checkbox" name="expertise" value="Math">Math</label>
                            <label><input type="checkbox" name="expertise" value="Science">Science</label>
                            <label><input type="checkbox" name="expertise" value="Sindhi">Sindhi</label>
                            <label><input type="checkbox" name="expertise" value="Islamiat">Islamiat</label>
                            <label><input type="checkbox" name="expertise" value="Drawing">Drawing</label>
                            <label><input type="checkbox" name="expertise" value="Physics">Physics</label>
                            <label><input type="checkbox" name="expertise" value="Chemistry">Chemistry</label>
                            <label><input type="checkbox" name="expertise" value="Biology">Biology</label>
                            <label><input type="checkbox" name="expertise" value="Social/Pak Study">Social / Pak Study</label>
                            <label><input type="checkbox" name="expertise" value="Urdu">Urdu</label>
                            <label><input type="checkbox" name="expertise" value="Civics">Civics</label>
                            <label><input type="checkbox" name="expertise" value="Home Economics">Home Economics</label>
                        </div>
                    </div>

                    <h3>Class(es) and Subject(s) Taught</h3>
                    <div class="form-group full-width">
                        <table class="form-table">
                            <thead><tr><th>Class(es) Taught</th><th>Subject(s) Taught</th></tr></thead>
                            <tbody>
                                <tr><td><label><input type="checkbox" name="class_taught" value="KG"> KG/Kachi</label></td><td><input type="text" name="subject_kg"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="I"> I</label></td><td><input type="text" name="subject_i"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="II"> II</label></td><td><input type="text" name="subject_ii"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="III"> III</label></td><td><input type="text" name="subject_iii"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="IV"> IV</label></td><td><input type="text" name="subject_iv"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="V"> V</label></td><td><input type="text" name="subject_v"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="VI"> VI</label></td><td><input type="text" name="subject_vi"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="VII"> VII</label></td><td><input type="text" name="subject_vii"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="VIII"> VIII</label></td><td><input type="text" name="subject_viii"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="IX"> IX</label></td><td><input type="text" name="subject_ix"></td></tr>
                                <tr><td><label><input type="checkbox" name="class_taught" value="X"> X</label></td><td><input type="text" name="subject_x"></td></tr>
                            </tbody>
                        </table>
                    </div>

                    <h3>Training(s) Attended</h3>
                    <div class="form-group"><label for="training-subject">Training Subject</label><input type="text" id="training-subject" name="training_subject"></div>
                    <div class="form-group"><label>Training Grade</label><div class="checkbox-group" style="display: grid; grid-template-columns: repeat(6, 1fr);"><label><input type="checkbox" name="training_grade" value="KG">KG</label><label><input type="checkbox" name="training_grade" value="I">I</label><label><input type="checkbox" name="training_grade" value="II">II</label><label><input type="checkbox" name="training_grade" value="III">III</label><label><input type="checkbox" name="training_grade" value="IV">IV</label><label><input type="checkbox" name="training_grade" value="V">V</label><label><input type="checkbox" name="training_grade" value="VI">VI</label><label><input type="checkbox" name="training_grade" value="VII">VII</label><label><input type="checkbox" name="training_grade" value="VIII">VIII</label><label><input type="checkbox" name="training_grade" value="IX">IX</label><label><input type="checkbox" name="training_grade" value="X">X</label></div></div>
                    <div class="form-group"><label for="training-firm-sef">Training Firm SEF</label><input type="text" id="training-firm-sef" name="training_firm_sef"></div>
                    <div class="form-group"><label for="training-firm-outsource">Training Firm Out Source</label><input type="text" id="training-firm-outsource" name="training_firm_outsource"></div>

                    <h3>Teacher’s Additional Information</h3>
                    <div class="form-group"><label for="bank-account">Teacher’s Bank Account</label><input type="text" id="bank-account" name="bank_account"></div>
                    <div class="form-group"><label for="teacher-email">Teacher’s E-mail ID</label><input type="email" id="teacher-email" name="email"></div>
                    <div class="form-group full-width"><label for="postal-address">Teacher’s Postal Address</label><textarea id="postal-address" name="postal_address"></textarea></div>
                    <div class="form-group"><label for="teacher-contact">Teacher’s Contact</label><input type="text" id="teacher-contact" name="contact"></div>

                    <h3>Submission Details</h3>
                    <div class="form-group"><label for="submitted-by">Submitted By (Signature / Name)</label><input type="text" id="submitted-by" name="submitted_by"></div>
                    <div class="form-group"><label for="submission-operator">School Operator</label><input type="text" id="submission-operator" name="submission_operator"></div>
                    <div class="form-group"><label for="submission-school-code">School Code</label><input type="text" id="submission-school-code" name="submission_school_code"></div>
                    <div class="form-group"><label for="submission-district">District</label><input type="text" id="submission-district" name="submission_district"></div>
                    <div class="form-group full-width"><label for="submission-date">Date of Submission</label><input type="date" id="submission-date" name="submission_date"></div>

                    <button type="submit">Save Teacher Profile</button>
                </form>
            </div>
        </div>

        <!-- Staff Salary Management Content -->
        <div id="staff-salary-content" class="module-content">
            <div id="staff-salary-list-view">
                <div class="list-header">
                    <h2>Staff Salary Records</h2>
                    <button class="add-new-button" id="addNewSalary"><i class="fas fa-plus"></i> Add New Salary Record</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Name</th><th>Designation</th><th>Monthly Salary</th><th>Status</th><th>Payment Date</th><th>Actions</th></tr></thead>
                    <tbody id="staff-salary-tbody"></tbody>
                </table>
            </div>
            <div id="staff-salary-form-view" style="display: none;">
                <h2>Staff Salary Management Form</h2>
                <form class="profile-form" id="staff-salary-form">
                    <input type="hidden" id="staff-salary-record-id" name="id">
                    <div class="form-group"><label for="salary-campus">Campus</label><input type="text" id="salary-campus" name="campus" required></div>
                    <div class="form-group"><label for="salary-name">Name</label><input type="text" id="salary-name" name="name" required></div>
                    <div class="form-group"><label for="salary-cnic">CNIC</label><input type="text" id="salary-cnic" name="cnic" placeholder="XXXXX-XXXXXXX-X" required></div>
                    <div class="form-group"><label for="salary-phone">Phone Number</label><input type="text" id="salary-phone" name="phone_number" placeholder="03XX-XXXXXXX" required></div>
                    <div class="form-group"><label for="salary-designation">Designation / Job Category</label>
                        <select id="salary-designation" name="designation" required>
                            <option value="">-- Select Category --</option>
                            <option value="Staff Admin">Staff Admin</option>
                            <option value="Supervisor">Supervisor</option>
                            <option value="Principal">Principal</option>
                            <option value="Teacher">Teacher</option>
                            <option value="Assistant Teacher">Assistant Teacher</option>
                            <option value="Peon">Peon</option>
                            <option value="Watchman">Watchman</option>
                            <option value="Transport Staff">Transport Staff</option>
                        </select>
                    </div>
                    <div class="form-group"><label for="salary-account-number">Account Number</label><input type="text" id="salary-account-number" name="account_number"></div>
                    <div class="form-group"><label for="salary-monthly-salary">Monthly Salary</label><input type="number" id="salary-monthly-salary" name="monthly_salary" required></div>
                    <div class="form-group"><label for="salary-advance-date">Advance - Date</label><input type="date" id="salary-advance-date" name="advance_date"></div>
                    <div class="form-group"><label for="salary-deduction">Deduction Amount</label><input type="number" id="salary-deduction" name="deduction" value="0"></div>
                    <div class="form-group"><label>Paid / Unpaid Status</label>
                        <div class="radio-group">
                            <input type="radio" id="status-paid" name="paid_unpaid_status" value="Paid" required><label for="status-paid">Paid</label>
                            <input type="radio" id="status-unpaid" name="paid_unpaid_status" value="Unpaid"><label for="status-unpaid">Unpaid</label>
                        </div>
                    </div>
                    <div class="form-group"><label for="salary-paid-date">Payment Date</label><input type="date" id="salary-paid-date" name="paid_date"></div>
                    <div class="form-group full-width"><label>Payment Method</label>
                        <div class="radio-group">
                            <input type="radio" id="method-cash" name="payment_method" value="Cash"><label for="method-cash">Cash</label>
                            <input type="radio" id="method-account" name="payment_method" value="Account"><label for="method-account">Account</label>
                            <input type="radio" id="method-online" name="payment_method" value="Online"><label for="method-online">Online</label>
                            <input type="radio" id="method-other" name="payment_method" value="Other"><label for="method-other">Other</label>
                        </div>
                    </div>
                    <button type="submit">Save Salary Record</button>
                </form>
            </div>
        </div>

        <!-- Transportation Management Content (NEW) -->
        <div id="transportation-content" class="module-content">
            <div id="transport-list-view">
                <div class="list-header">
                    <h2>Transportation Records</h2>
                    <button class="add-new-button" id="addNewTransport"><i class="fas fa-plus"></i> Add New Transport Record</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Vehicle Type</th><th>Mode</th><th>Payable Amount</th><th>Status</th><th>Payment Date</th><th>Actions</th></tr></thead>
                    <tbody id="transport-tbody"></tbody>
                </table>
            </div>
            <div id="transport-form-view" style="display: none;">
                <h2>Transportation Management Form</h2>
                <form class="profile-form" id="transport-form">
                    <input type="hidden" id="transport-record-id" name="id">
                    <div class="form-group"><label for="transport-vehicle">Vehicle Identification</label><input type="text" id="transport-vehicle" name="vehicle" required></div>
                    <div class="form-group"><label for="transport-mode">Mode</label>
                        <select id="transport-mode" name="mode" required>
                            <option value="">-- Select Mode --</option>
                            <option value="Rickshaw">Rickshaw</option>
                            <option value="Suzuki Pick Up">Suzuki Pick Up</option>
                            <option value="Van/Bus">Van/Bus</option>
                        </select>
                    </div>
                    <div class="form-group"><label for="transport-payable">Payable Amount</label><input type="number" id="transport-payable" name="payable" required></div>
                    <div class="form-group"><label for="transport-advance">Advance Payment</label><input type="number" id="transport-advance" name="advance"></div>
                    <div class="form-group"><label for="transport-date">Date</label><input type="date" id="transport-date" name="date" required></div>
                    <div class="form-group"><label for="transport-status">Paid / Unpaid</label>
                        <select id="transport-status" name="paid_unpaid_status" required>
                            <option value="Unpaid">Unpaid</option>
                            <option value="Paid">Paid</option>
                        </select>
                    </div>
                    <button type="submit">Save Transport Record</button>
                </form>
            </div>
        </div>

        <!-- Books & Stationery Content (NEW) -->
        <div id="books-stationery-content" class="module-content">
            <div id="stationary-list-view">
                <div class="list-header">
                    <h2>Books & Stationery Records</h2>
                    <button class="add-new-button" id="addNewStationary"><i class="fas fa-plus"></i> Add New Stock Record</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Campus</th><th>Class</th><th>Student Name</th><th>Category</th><th>Quantity</th><th>Actions</th></tr></thead>
                    <tbody id="stationary-tbody"></tbody>
                </table>
            </div>
            <div id="stationary-form-view" style="display: none;">
                <h2>Books & Stationery Form</h2>
                <form class="profile-form" id="stationary-form">
                    <input type="hidden" id="stationary-record-id" name="id">
                    <div class="form-group"><label for="stationary-campus">Campus</label><input type="text" id="stationary-campus" name="campus" required></div>
                    <div class="form-group"><label for="stationary-class">Class</label><input type="text" id="stationary-class" name="class" required></div>
                    <div class="form-group"><label for="stationary-student-name">Student Name</label><input type="text" id="stationary-student-name" name="student_name" required></div>
                    <div class="form-group"><label for="stationary-category">Category</label>
                        <select id="stationary-category" name="category" required>
                            <option value="">-- Select Category --</option>
                            <option value="Books">Books</option>
                            <option value="Stationery">Stationery</option>
                        </select>
                    </div>
                    <div class="form-group"><label for="stationary-quntity">Quantity</label><input type="number" id="stationary-quntity" name="quntity" required></div>
                    <div class="form-group"><label for="stationary-price">Price</label><input type="number" id="stationary-price" name="price" required></div>
                    <button type="submit">Save Stock Record</button>
                </form>
            </div>
        </div>

        <!-- Construction Payments Content (NEW) -->
        <div id="construction-content" class="module-content">
            <div id="construction-list-view">
                <div class="list-header">
                    <h2>Construction Payments Records</h2>
                    <button class="add-new-button" id="addNewConstruction"><i class="fas fa-plus"></i> Add New Construction Record</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Purchase ID</th><th>Material</th><th>Payable Amount</th><th>Status</th><th>Advance Date</th><th>Actions</th></tr></thead>
                    <tbody id="construction-tbody"></tbody>
                </table>
            </div>
            <div id="construction-form-view" style="display: none;">
                <h2>Construction Payments Form</h2>
                <form class="profile-form" id="construction-form">
                    <input type="hidden" id="construction-record-id" name="id">
                    <div class="form-group"><label for="construction-purchase-id">Purchase ID</label><input type="text" id="construction-purchase-id" name="purchase_id" required></div>
                    <div class="form-group"><label for="construction-material">Material</label><input type="text" id="construction-material" name="material" required></div>
                    <div class="form-group"><label for="construction-quntity">Quantity</label><input type="number" id="construction-quntity" name="quntity" required></div>
                    <div class="form-group"><label for="construction-unit-price">Unit Price</label><input type="number" id="construction-unit-price" name="unit_price" required></div>
                    <div class="form-group"><label for="construction-payable-amount">Payable Amount</label><input type="number" id="construction-payable-amount" name="payable_amount" required></div>
                    <div class="form-group"><label for="construction-advance-date">Advance Date</label><input type="date" id="construction-advance-date" name="advance_date"></div>
                    <div class="form-group"><label for="construction-status">Paid / Unpaid</label>
                        <select id="construction-status" name="paid_unpaid_status" required>
                            <option value="Unpaid">Unpaid</option>
                            <option value="Paid">Paid</option>
                        </select>
                    </div>
                    <button type="submit">Save Construction Record</button>
                </form>
            </div>
        </div>

        <!-- Furniture Management Content (NEW) -->
        <div id="furniture-content" class="module-content">
            <div id="furniture-list-view">
                <div class="list-header">
                    <h2>Furniture Management Records</h2>
                    <button class="add-new-button" id="addNewFurniture"><i class="fas fa-plus"></i> Add New Furniture Record</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Repairing Item</th><th>Material Cost</th><th>Labor Cost</th><th>Total Payable</th><th>Status</th><th>Actions</th></tr></thead>
                    <tbody id="furniture-tbody"></tbody>
                </table>
            </div>
            <div id="furniture-form-view" style="display: none;">
                <h2>Furniture Management Form</h2>
                <form class="profile-form" id="furniture-form">
                    <input type="hidden" id="furniture-record-id" name="id">
                    <div class="form-group"><label for="furniture-repairing">Repairing Details</label><input type="text" id="furniture-repairing" name="repairing" required></div>
                    <div class="form-group"><label for="furniture-material">Material Cost</label><input type="number" id="furniture-material" name="material_cost" required></div>
                    <div class="form-group"><label for="furniture-labor">Labor Cost</label><input type="number" id="furniture-labor" name="labor_cost" required></div>
                    <div class="form-group"><label for="furniture-total-payable">Total Payable</label><input type="number" id="furniture-total-payable" name="total_payable" required></div>
                    <div class="form-group"><label for="furniture-advance-date">Advance Date</label><input type="date" id="furniture-advance-date" name="advance_date"></div>
                    <div class="form-group"><label for="furniture-status">Paid / Unpaid</label>
                        <select id="furniture-status" name="paid_unpaid_status" required>
                            <option value="Unpaid">Unpaid</option>
                            <option value="Paid">Paid</option>
                        </select>
                    </div>
                    <button type="submit">Save Furniture Record</button>
                </form>
            </div>
        </div>

        <!-- Labor Payments Content (NEW) -->
        <div id="labor-payments-content" class="module-content">
            <div id="labor-list-view">
                <div class="list-header">
                    <h2>Labor Payment Records</h2>
                    <button class="add-new-button" id="addNewLabor"><i class="fas fa-plus"></i> Add New Labor Payment Record</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Worker Name</th><th>Work Type</th><th>Days Worked</th><th>Total Payable</th><th>Status</th><th>Actions</th></tr></thead>
                    <tbody id="labor-tbody"></tbody>
                </table>
            </div>
            <div id="labor-form-view" style="display: none;">
                <h2>Labor Payments Form</h2>
                <form class="profile-form" id="labor-form">
                    <input type="hidden" id="labor-record-id" name="id">
                    <div class="form-group"><label for="labor-work-type">Work Type</label><input type="text" id="labor-work-type" name="work_type" required></div>
                    <div class="form-group"><label for="labor-worker-name">Worker Name</label><input type="text" id="labor-worker-name" name="worker_name" required></div>
                    <div class="form-group"><label for="labor-days-worked">Days Worked</label><input type="number" id="labor-days-worked" name="days_worked" required></div>
                    <div class="form-group"><label for="labor-wage-amount">Wage Amount (per day/total)</label><input type="number" id="labor-wage-amount" name="wage_amount" required></div>
                    <div class="form-group"><label for="labor-payable-amount">Payable Amount</label><input type="number" id="labor-payable-amount" name="payable_amount" required></div>
                    <div class="form-group"><label for="labor-advance-salary">Advance Salary</label><input type="number" id="labor-advance-salary" name="advance_salary"></div>
                    <div class="form-group"><label for="labor-status">Paid / Unpaid</label>
                        <select id="labor-status" name="paid_unpaid_status" required>
                            <option value="Unpaid">Unpaid</option>
                            <option value="Paid">Paid</option>
                        </select>
                    </div>
                    <button type="submit">Save Labor Record</button>
                </form>
            </div>
        </div>

        <!-- Vendor Payments Content (NEW) -->
        <div id="vendor-payments-content" class="module-content">
            <div id="vendor-list-view">
                <div class="list-header">
                    <h2>Vendor Payment Records</h2>
                    <button class="add-new-button" id="addNewVendor"><i class="fas fa-plus"></i> Add New Vendor Record</button>
                </div>
                <table class="list-table">
                    <thead><tr><th>Vendor Name</th><th>Category</th><th>Contact</th><th>Total Payable</th><th>Status</th><th>Actions</th></tr></thead>
                    <tbody id="vendor-tbody"></tbody>
                </table>
            </div>
            <div id="vendor-form-view" style="display: none;">
                <h2>Vendor Payments Form</h2>
                <form class="profile-form" id="vendor-form">
                    <input type="hidden" id="vendor-record-id" name="id">
                    <div class="form-group"><label for="vendor-id">ID</label><input type="text" id="vendor-id" name="vendor_id" required></div>
                    <div class="form-group"><label for="vendor-name">Name</label><input type="text" id="vendor-name" name="name" required></div>
                    <div class="form-group"><label for="vendor-contact">Contact</label><input type="text" id="vendor-contact" name="contact" required></div>
                    <div class="form-group"><label for="vendor-category">Category</label><input type="text" id="vendor-category" name="category" required></div>
                    <div class="form-group"><label for="vendor-total-payable">Total Payable</label><input type="number" id="vendor-total-payable" name="total_payable" required></div>
                    <div class="form-group"><label for="vendor-advance-date">Advance Date</label><input type="date" id="vendor-advance-date" name="advance_date"></div>
                    <div class="form-group"><label for="vendor-status">Paid / Unpaid</label>
                        <select id="vendor-status" name="paid_unpaid_status" required>
                            <option value="Unpaid">Unpaid</option>
                            <option value="Paid">Paid</option>
                        </select>
                    </div>
                    <div class="form-group"><label for="vendor-paid-date">Paid Date</label><input type="date" id="vendor-paid-date" name="paid_date"></div>
                    <button type="submit">Save Vendor Record</button>
                </form>
            </div>
        </div>

        <!-- Other Module Placeholders -->
        <div id="daily-expenses-content" class="module-content"><h2>Daily Expenses</h2></div>
        <div id="reports-dashboards-content" class="module-content"><h2>Reports & Dashboards</h2></div>
        <div id="user-role-content" class="module-content"><h2>User & Role Mgmt</h2></div>
    </div>

    <script>
        const { jsPDF } = window.jspdf;

        document.addEventListener('DOMContentLoaded', function() {
            const navigationMenu = document.getElementById('navigationMenu');
            const menuToggleArrow = document.getElementById('menuToggleArrow');
            const workplace = document.getElementById('workplace');
            const workplaceTitle = document.getElementById('workplace-title');
            const menuLinks = navigationMenu.querySelectorAll('a');
            const moduleContents = document.querySelectorAll('.module-content');

            // --- GR Register Elements ---
            const grListView = document.getElementById('gr-list-view');
            const grFormView = document.getElementById('gr-form-view');
            const addNewGRButton = document.getElementById('addNewGR');
            const grRecordsTbody = document.getElementById('gr-records-tbody');
            const grRegisterForm = document.getElementById('gr-register-form');
            const grRecordIdInput = document.getElementById('gr-record-id');

            // --- Student Profile Elements ---
            const profileListView = document.getElementById('profile-list-view');
            const profileFormView = document.getElementById('profile-form-view');
            const addNewProfileButton = document.getElementById('addNewProfile');
            const profilesTbody = document.getElementById('profiles-tbody');
            const studentProfileForm = document.getElementById('student-profile-form');
            const profileRecordIdInput = document.getElementById('profile-record-id');
            const studentPicInput = document.getElementById('student-pic');
            const studentPicPreview = document.getElementById('student-pic-preview');

            // --- Teacher Profile Elements ---
            const teacherListView = document.getElementById('teacher-list-view');
            const teacherFormView = document.getElementById('teacher-form-view');
            const addNewTeacherButton = document.getElementById('addNewTeacher');
            const teachersTbody = document.getElementById('teachers-tbody');
            const teacherProfileForm = document.getElementById('teacher-profile-form');
            const teacherRecordIdInput = document.getElementById('teacher-record-id');

            // --- Staff Salary Elements ---
            const staffSalaryListView = document.getElementById('staff-salary-list-view');
            const staffSalaryFormView = document.getElementById('staff-salary-form-view');
            const addNewSalaryButton = document.getElementById('addNewSalary');
            const salaryRecordsTbody = document.getElementById('staff-salary-tbody');
            const staffSalaryForm = document.getElementById('staff-salary-form');
            const staffSalaryRecordIdInput = document.getElementById('staff-salary-record-id');

            // --- Transportation Elements (NEW) ---
            const transportListView = document.getElementById('transport-list-view');
            const transportFormView = document.getElementById('transport-form-view');
            const addNewTransportButton = document.getElementById('addNewTransport');
            const transportTbody = document.getElementById('transport-tbody');
            const transportForm = document.getElementById('transport-form');
            const transportRecordIdInput = document.getElementById('transport-record-id');

            // --- Stationery Elements (NEW) ---
            const stationaryListView = document.getElementById('stationary-list-view');
            const stationaryFormView = document.getElementById('stationary-form-view');
            const addNewStationaryButton = document.getElementById('addNewStationary');
            const stationaryTbody = document.getElementById('stationary-tbody');
            const stationaryForm = document.getElementById('stationary-form');
            const stationaryRecordIdInput = document.getElementById('stationary-record-id');

            // --- Construction Elements (NEW) ---
            const constructionListView = document.getElementById('construction-list-view');
            const constructionFormView = document.getElementById('construction-form-view');
            const addNewConstructionButton = document.getElementById('addNewConstruction');
            const constructionTbody = document.getElementById('construction-tbody');
            const constructionForm = document.getElementById('construction-form');
            const constructionRecordIdInput = document.getElementById('construction-record-id');

            // --- Labor Payments Elements (NEW) ---
            const laborListView = document.getElementById('labor-list-view');
            const laborFormView = document.getElementById('labor-form-view');
            const addNewLaborButton = document.getElementById('addNewLabor');
            const laborTbody = document.getElementById('labor-tbody');
            const laborForm = document.getElementById('labor-form');
            const laborRecordIdInput = document.getElementById('labor-record-id');

            // --- Furniture Elements (NEW) ---
            const furnitureListView = document.getElementById('furniture-list-view');
            const furnitureFormView = document.getElementById('furniture-form-view');
            const addNewFurnitureButton = document.getElementById('addNewFurniture');
            const furnitureTbody = document.getElementById('furniture-tbody');
            const furnitureForm = document.getElementById('furniture-form');
            const furnitureRecordIdInput = document.getElementById('furniture-record-id');

            // --- Vendor Payments Elements (NEW) ---
            const vendorListView = document.getElementById('vendor-list-view');
            const vendorFormView = document.getElementById('vendor-form-view');
            const addNewVendorButton = document.getElementById('addNewVendor');
            const vendorTbody = document.getElementById('vendor-tbody');
            const vendorForm = document.getElementById('vendor-form');
            const vendorRecordIdInput = document.getElementById('vendor-record-id');


            // --- Dummy Data ---
            let grRecords = [
                { id: 1, phase: '1', gr_no: 'GR001', student_father_name: 'Ahmed Ali Khan', admitted_class: 'Class 5', admission_date: '2020-09-01', place_of_birth: 'Karachi', dob: '2010-01-15', dob_in_words: 'Fifteenth January Two Thousand Ten', caste: 'Pathan', religion: 'Islam', previous_school: 'City School', bringing_gr_no: '', leaving_date: '', leaving_class: '', leaving_reason: '', remarks: '' },
            ];
            let studentProfiles = [
                { id: 1, school_code: 'SC01', student_name_profile: 'Hassan Raza', father_name_profile: 'Raza Mehmood', current_class: 'Class 8', school_name: 'Global Public School', phase: '2', district: 'Central', taluka: 'Gulberg', uc: 'UC-4', village: 'N/A', father_cnic: '42201-1234567-1', religion_profile: 'Islam', gender: 'Male', dob_profile: '2008-11-22', home_address: 'House 123, Block B', admission_date_profile: '2018-04-05', class_admitted_profile: 'Class 1', recent_school_name: 'Little Angels School', parents_contact: '0300-1112233', alternate_contact: '', date_submission: '2018-04-01' },
            ];
            let teacherProfiles = [
                { id: 1, teacher_name: 'Sajid Mehmood', cnic: '42201-9876543-1', designation: 'Teacher', contact: '0333-1234567', school_code: 'SC01', school_name: 'Global Public School', school_category: 'Elementary', school_operator_name: 'Jane Doe', district: 'Central', phase: '2', shift: 'Morning', taluka: 'Gulberg', uc: 'UC-4', village: 'N/A', nearby_place: 'Main Market', father_husband_name: 'Junaid Khan', religion: 'Islam', gender: 'Male', dob: '1985-05-10', marital_status: 'Married', date_joining: '2010-08-01', starting_salary: '50000', current_salary: '100000', teaching_experience: '13', sef_training: 'Yes', specialization: 'Science', expertise: ['Science', 'Math'], class_taught: ['VI', 'VII', 'VIII'], subject_vi: 'Science, Math', subject_vii: 'Science', subject_viii: 'Math' },
                { id: 2, teacher_name: 'Aisha Siddiqui', cnic: '42101-2345678-2', designation: 'Head Teacher', contact: '0345-7654321' }
            ];
            let staffSalaryRecords = [
                { id: 1, campus: 'Main Campus', name: 'Zainab Qureshi', designation: 'Principal', monthly_salary: 100000, paid_unpaid_status: 'Paid', paid_date: '2023-11-01', phone_number: '03211234567', cnic: '12345-6789012-3', account_number: 'PK01123456789', deduction: 0, advance_date: '2023-10-15', payment_method: 'Account' },
                { id: 2, campus: 'Main Campus', name: 'Muhammad Bilal', designation: 'Watchman', monthly_salary: 30000, paid_unpaid_status: 'Unpaid', paid_date: '', phone_number: '03009876543', cnic: '98765-4321098-7', account_number: 'PK01987654321', deduction: 0, advance_date: '', payment_method: 'Cash' }
            ];
            let transportationRecords = [
                { id: 1, vehicle: 'Rickshaw 1', mode: 'Rickshaw', payable: 5000, advance: 1000, date: '2023-11-01', paid_unpaid_status: 'Unpaid' }
            ];
            let stationaryRecords = [
                { id: 1, campus: 'North', class: 'KG', student_name: 'Ali Raza', category: 'Books', quntity: 1, price: 1500 }
            ];
            let constructionRecords = [
                { id: 1, purchase_id: 'C001', material: 'Cement Bags', quntity: 10, unit_price: 1200, payable_amount: 12000, advance_date: '2023-10-20', paid_unpaid_status: 'Unpaid' }
            ];
            let laborRecords = [
                { id: 1, work_type: 'Painting', worker_name: 'Samiullah', days_worked: 5, wage_amount: 10000, payable_amount: 10000, advance_salary: 0, paid_unpaid_status: 'Unpaid' }
            ];
            let furnitureRecords = [
                { id: 1, repairing: 'Desk repair', material_cost: 500, labor_cost: 1500, total_payable: 2000, advance_date: '2023-10-20', paid_unpaid_status: 'Paid' }
            ];
            let vendorRecords = [
                { id: 1, vendor_id: 'V001', name: 'Pak Stationary', contact: '021-3456789', category: 'Stationery Supplier', total_payable: 25000, advance_date: '2023-10-01', paid_unpaid_status: 'Paid', paid_date: '2023-10-25' }
            ];

            // --- PDF Generation Utility Function ---
            /**
             * Generates a structured PDF document using jsPDF.
             * @param {string} title - The main title of the document.
             * @param {Array<Object>} sections - Array of objects, each representing a section in the PDF.
             *   Each section object has properties: { heading: string, fields: Array<{key: string, value: string}> }
             *   The field array contains objects with key-value pairs for display.
             */
            function generateStructuredPdf(title, sections, filename) {
                const doc = new jsPDF();
                let y = 20;

                doc.setFontSize(18);
                doc.text(title, 105, y, { align: "center" });
                y += 10;
                doc.setDrawColor(0); // Black color for lines
                doc.setLineWidth(0.5);
                doc.line(20, y, 190, y); // Header separator line
                y += 10;

                doc.setFontSize(12);
                sections.forEach(section => {
                    // Check for new page before starting new section
                    if (y > 280) {
                        doc.addPage();
                        y = 20;
                    }
                    doc.setFontSize(14);
                    doc.text(section.heading, 20, y);
                    y += 5;
                    doc.setLineWidth(0.2);
                    doc.line(20, y, 190, y); // Section separator line
                    y += 5;

                    doc.setFontSize(12);
                    section.fields.forEach(field => {
                        if (y > 280) { // Check for new page before adding new line
                            doc.addPage();
                            y = 20;
                        }
                        doc.text(`${field.key}: ${field.value}`, 20, y);
                        y += 8;
                    });
                    y += 10; // Extra space after section
                });

                doc.save(filename);
            }

            // --- View Toggling and Main Navigation ---
            menuToggleArrow.addEventListener('click', () => {
                navigationMenu.classList.toggle('closed');
                workplace.classList.toggle('shifted');
            });

            menuLinks.forEach(link => {
                link.addEventListener('click', function(event) {
                    event.preventDefault();
                    const moduleId = this.getAttribute('data-module');
                    workplaceTitle.textContent = this.querySelector('.menu-text').textContent;

                    moduleContents.forEach(content => content.classList.remove('active'));
                    const activeContent = document.getElementById(moduleId + '-content');
                    if (activeContent) activeContent.classList.add('active');

                    // Default views for modules
                    if (moduleId === 'students-gr-register') showGRListView();
                    else if (moduleId === 'students-profiles') showProfileListView();
                    else if (moduleId === 'teachers-profile') showTeacherListView();
                    else if (moduleId === 'staff-salary') showStaffSalaryListView();
                    else if (moduleId === 'transportation') showTransportationListView();
                    else if (moduleId === 'books-stationery') showStationaryListView();
                    else if (moduleId === 'construction') showConstructionListView();
                    else if (moduleId === 'furniture') showFurnitureListView();
                    else if (moduleId === 'vendor-payments') showVendorListView();
                });
            });
            document.querySelector('[data-module="dashboard"]').classList.add('active-link');


            // --- GR Register Functions ---
            function renderGRRecords() {
                grRecordsTbody.innerHTML = '';
                grRecords.forEach(record => {
                    const parts = record.student_father_name.split(' ');
                    let studentNameDisplay = parts.length > 2 ? parts.slice(0, -2).join(' ') : (parts[0] || 'N/A');
                    let fatherNameDisplay = parts.length > 2 ? parts.slice(-2).join(' ') : (parts[1] || 'N/A');
                    const row = grRecordsTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.gr_no}</td><td>${studentNameDisplay}</td><td>${fatherNameDisplay}</td>
                        <td>${record.admitted_class}</td><td>${record.admission_date}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                grRecordsTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadGRPdf(e.currentTarget.dataset.id)));
                grRecordsTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditGRRecord(e.currentTarget.dataset.id)));
                grRecordsTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteGRRecord(e.currentTarget.dataset.id)));
            }
            function showGRListView() { grListView.style.display = 'block'; grFormView.style.display = 'none'; workplaceTitle.textContent = 'Students GR Register'; renderGRRecords(); }
            function showGRFormView(isEditing = false) { grListView.style.display = 'none'; grFormView.style.display = 'block'; if (!isEditing) { grRegisterForm.reset(); grRecordIdInput.value = ''; } }
            addNewGRButton.addEventListener('click', () => { showGRFormView(false); workplaceTitle.textContent = 'Add New Student GR'; });
            grRegisterForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(grRegisterForm);
                const recordData = Object.fromEntries(formData.entries());
                if (grRecordIdInput.value) { const recordId = parseInt(grRecordIdInput.value); const index = grRecords.findIndex(r => r.id === recordId); if (index !== -1) grRecords[index] = { ...grRecords[index], ...recordData };
                } else { recordData.id = grRecords.length > 0 ? Math.max(...grRecords.map(r => r.id)) + 1 : 1; grRecords.push(recordData); }
                showGRListView();
            });
            function handleEditGRRecord(id) {
                const record = grRecords.find(r => r.id === parseInt(id));
                if (record) { showGRFormView(true); workplaceTitle.textContent = `Edit Student GR: ${record.gr_no}`; for (const key in record) { if (grRegisterForm.elements[key]) { grRegisterForm.elements[key].value = record[key]; } } }
            }
            function handleDeleteGRRecord(id) { if (confirm('Are you sure you want to delete this GR record?')) { grRecords = grRecords.filter(r => r.id !== parseInt(id)); renderGRRecords(); } }
            function handleDownloadGRPdf(id) {
                const record = grRecords.find(r => r.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Basic Student Information",
                        fields: [
                            { key: "GR Number", value: record.gr_no },
                            { key: "Student Name", value: record.student_father_name },
                            { key: "Phase", value: record.phase || 'N/A' },
                            { key: "Date of Birth", value: record.date_of_birth },
                            { key: "Place of Birth", value: record.place_of_birth },
                            { key: "Caste", value: record.caste },
                            { key: "Religion", value: record.religion },
                        ]
                    },
                    {
                        heading: "Admission and Schooling Details",
                        fields: [
                            { key: "Class Admitted", value: record.admitted_class },
                            { key: "Date of Admission", value: record.admission_date },
                            { key: "Previous School", value: record.previous_school },
                            { key: "Previous GR No.", value: record.bringing_gr_no || 'N/A' }
                        ]
                    },
                    {
                        heading: "School Leaving Details",
                        fields: [
                            { key: "Leaving Date", value: record.leaving_date || 'N/A' },
                            { key: "Leaving Class", value: record.leaving_class || 'N/A' },
                            { key: "Reason for Leaving", value: record.leaving_reason || 'N/A' }
                        ]
                    },
                    {
                        heading: "Remarks",
                        fields: [
                            { key: "Remarks", value: record.remarks || 'N/A' }
                        ]
                    }
                ];

                generateStructuredPdf("Student General Register Record", sections, `GR_Record_${record.gr_no}.pdf`);
            }

            // --- Student Profile Functions ---
            function renderStudentProfiles() {
                profilesTbody.innerHTML = '';
                studentProfiles.forEach(profile => {
                    const row = profilesTbody.insertRow();
                    row.innerHTML = `
                        <td>${profile.school_code}</td><td>${profile.student_name_profile}</td><td>${profile.father_name_profile}</td>
                        <td>${profile.current_class}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${profile.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${profile.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${profile.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                profilesTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadProfilePdf(e.currentTarget.dataset.id)));
                profilesTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditProfileRecord(e.currentTarget.dataset.id)));
                profilesTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteProfileRecord(e.currentTarget.dataset.id)));
            }
            function showProfileListView() { profileListView.style.display = 'block'; profileFormView.style.display = 'none'; workplaceTitle.textContent = 'Students Profiles'; renderStudentProfiles(); }
            function showProfileFormView(isEditing = false) { profileListView.style.display = 'none'; profileFormView.style.display = 'block'; if (!isEditing) { studentProfileForm.reset(); profileRecordIdInput.value = ''; studentPicPreview.innerHTML = `<span>No Image</span>`; } }
            addNewProfileButton.addEventListener('click', () => { showProfileFormView(false); workplaceTitle.textContent = 'Add New Student Profile'; });
            studentProfileForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(studentProfileForm);
                const profileData = Object.fromEntries(formData.entries());
                if (profileRecordIdInput.value) { const recordId = parseInt(profileRecordIdInput.value); const index = studentProfiles.findIndex(p => p.id === recordId); if (index !== -1) studentProfiles[index] = { ...studentProfiles[index], ...profileData };
                } else { profileData.id = studentProfiles.length > 0 ? Math.max(...studentProfiles.map(p => p.id)) + 1 : 1; studentProfiles.push(profileData); }
                showProfileListView();
            });
            function handleEditProfileRecord(id) {
                const profile = studentProfiles.find(p => p.id === parseInt(id));
                if (profile) { showProfileFormView(true); workplaceTitle.textContent = `Edit Profile: ${profile.student_name_profile}`; for (const key in profile) { if (studentProfileForm.elements[key]) { studentProfileForm.elements[key].value = profile[key]; } } studentPicPreview.innerHTML = `<span>No Image</span>`; }
            }
            function handleDeleteProfileRecord(id) { if (confirm('Are you sure you want to delete this student profile?')) { studentProfiles = studentProfiles.filter(p => p.id !== parseInt(id)); renderStudentProfiles(); } }
            function handleDownloadProfilePdf(id) {
                const profile = studentProfiles.find(p => p.id === parseInt(id));
                if (!profile) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "School Information",
                        fields: [
                            { key: "School Code", value: profile.school_code || 'N/A' },
                            { key: "School Name", value: profile.school_name || 'N/A' },
                            { key: "Phase", value: profile.phase || 'N/A' },
                            { key: "District", value: profile.district || 'N/A' },
                            { key: "Taluka", value: profile.taluka || 'N/A' },
                            { key: "Union Council (UC)", value: profile.uc || 'N/A' },
                            { key: "Village", value: profile.village || 'N/A' }
                        ]
                    },
                    {
                        heading: "Student Basic Information",
                        fields: [
                            { key: "Name of Student", value: profile.student_name_profile || 'N/A' },
                            { key: "Father's Name", value: profile.father_name_profile || 'N/A' },
                            { key: "Father's CNIC", value: profile.father_cnic || 'N/A' },
                            { key: "Date of Birth", value: profile.dob_profile || 'N/A' },
                            { key: "Gender", value: profile.gender || 'N/A' },
                            { key: "Religion", value: profile.religion_profile || 'N/A' },
                            { key: "Home Address", value: profile.home_address || 'N/A' }
                        ]
                    },
                    {
                        heading: "Admission and Academic Details",
                        fields: [
                            { key: "Current Class", value: profile.current_class || 'N/A' },
                            { key: "Class Admitted", value: profile.class_admitted_profile || 'N/A' },
                            { key: "Admission Date", value: profile.admission_date_profile || 'N/A' },
                            { key: "Most Recent School Name", value: profile.recent_school_name || 'N/A' }
                        ]
                    },
                    {
                        heading: "Contact Details",
                        fields: [
                            { key: "Parents Contact", value: profile.parents_contact || 'N/A' },
                            { key: "Alternate Contact", value: profile.alternate_contact || 'N/A' }
                        ]
                    }
                ];

                generateStructuredPdf("Student Profile Record", sections, `Student_Profile_${profile.student_name_profile}.pdf`);
            }

            // --- Teacher Profile Functions ---
            function renderTeacherProfiles() {
                teachersTbody.innerHTML = '';
                teacherProfiles.forEach(profile => {
                    const row = teachersTbody.insertRow();
                    row.innerHTML = `
                        <td>${profile.teacher_name || 'N/A'}</td><td>${profile.cnic || 'N/A'}</td><td>${profile.designation || 'N/A'}</td><td>${profile.contact || 'N/A'}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${profile.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${profile.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${profile.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                teachersTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadTeacherPdf(e.currentTarget.dataset.id)));
                teachersTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditTeacherRecord(e.currentTarget.dataset.id)));
                teachersTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteTeacherRecord(e.currentTarget.dataset.id)));
            }
            function showTeacherListView() { teacherListView.style.display = 'block'; teacherFormView.style.display = 'none'; workplaceTitle.textContent = 'Teachers Profile'; renderTeacherProfiles(); }
            function showTeacherFormView(isEditing = false) { teacherListView.style.display = 'none'; teacherFormView.style.display = 'block'; if (!isEditing) { teacherProfileForm.reset(); teacherRecordIdInput.value = ''; } }
            addNewTeacherButton.addEventListener('click', () => { showTeacherFormView(false); workplaceTitle.textContent = 'Add New Teacher Profile'; });
            teacherProfileForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(teacherProfileForm);
                const profileData = Object.fromEntries(formData.entries());

                // Handle multi-select checkboxes
                profileData.qualification = formData.getAll('qualification');
                profileData.prof_qualification = formData.getAll('prof_qualification');
                profileData.expertise = formData.getAll('expertise');
                profileData.class_taught = formData.getAll('class_taught');
                profileData.training_grade = formData.getAll('training_grade');

                if (teacherRecordIdInput.value) { const recordId = parseInt(teacherRecordIdInput.value); const index = teacherProfiles.findIndex(p => p.id === recordId); if (index !== -1) teacherProfiles[index] = { ...teacherProfiles[index], ...profileData };
                } else { profileData.id = teacherProfiles.length > 0 ? Math.max(...teacherProfiles.map(p => p.id)) + 1 : 1; teacherProfiles.push(profileData); }
                showTeacherListView();
            });
             function handleEditTeacherRecord(id) {
                const profile = teacherProfiles.find(p => p.id === parseInt(id));
                if (profile) {
                    showTeacherFormView(true);
                    workplaceTitle.textContent = `Edit Teacher: ${profile.teacher_name}`;
                    teacherProfileForm.reset(); // First reset to clear all fields

                    // Populate text/date/select fields
                    for (const key in profile) {
                        if (typeof profile[key] !== 'object' && teacherProfileForm.elements[key]) {
                            const element = teacherProfileForm.elements[key];
                            if (element.type === 'radio') {
                                document.querySelector(`input[name="${key}"][value="${profile[key]}"]`).checked = true;
                            } else {
                                element.value = profile[key];
                            }
                        }
                    }
                    // Populate checkboxes
                    ['qualification', 'prof_qualification', 'expertise', 'class_taught', 'training_grade'].forEach(groupName => {
                        if (Array.isArray(profile[groupName])) {
                            profile[groupName].forEach(value => {
                                const checkbox = document.querySelector(`input[name="${groupName}"][value="${value}"]`);
                                if (checkbox) checkbox.checked = true;
                            });
                        }
                    });
                }
            }
            function handleDeleteTeacherRecord(id) { if (confirm('Are you sure you want to delete this teacher profile?')) { teacherProfiles = teacherProfiles.filter(p => p.id !== parseInt(id)); renderTeacherProfiles(); } }
            function handleDownloadTeacherPdf(id) {
                const record = teacherProfiles.find(p => p.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Personal Information",
                        fields: [
                            { key: "Teacher Name", value: record.teacher_name || 'N/A' },
                            { key: "Father/Husband Name", value: record.father_husband_name || 'N/A' },
                            { key: "CNIC Number", value: record.cnic || 'N/A' },
                            { key: "Date of Birth", value: record.dob || 'N/A' },
                            { key: "Gender", value: record.gender || 'N/A' },
                            { key: "Marital Status", value: record.marital_status || 'N/A' }
                        ]
                    },
                    {
                        heading: "School & Employment Information",
                        fields: [
                            { key: "School Code", value: record.school_code || 'N/A' },
                            { key: "School Name", value: record.school_name || 'N/A' },
                            { key: "Designation", value: record.designation || 'N/A' },
                            { key: "Date of Joining", value: record.date_joining || 'N/A' },
                            { key: "Teaching Experience", value: record.teaching_experience || 'N/A' }
                        ]
                    },
                    {
                        heading: "Contact Details",
                        fields: [
                            { key: "Contact Number", value: record.contact || 'N/A' },
                            { key: "Email ID", value: record.email || 'N/A' },
                            { key: "Postal Address", value: record.postal_address || 'N/A' },
                            { key: "Bank Account", value: record.bank_account || 'N/A' }
                        ]
                    },
                    {
                        heading: "Qualifications & Expertise",
                        fields: [
                            { key: "Qualification", value: Array.isArray(record.qualification) ? record.qualification.join(', ') : 'N/A' },
                            { key: "Professional Qualification", value: Array.isArray(record.prof_qualification) ? record.prof_qualification.join(', ') : 'N/A' },
                            { key: "Specialization", value: record.specialization || 'N/A' },
                            { key: "Subject Expertise", value: Array.isArray(record.expertise) ? record.expertise.join(', ') : 'N/A' },
                            { key: "SEF Training Attended", value: record.sef_training || 'N/A' }
                        ]
                    }
                ];

                generateStructuredPdf("Teacher Profile Record", sections, `Teacher_Profile_${record.teacher_name}.pdf`);
            }

            // --- Staff Salary Functions ---
            function renderStaffSalaryRecords() {
                salaryRecordsTbody.innerHTML = '';
                staffSalaryRecords.forEach(record => {
                    const row = salaryRecordsTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.name}</td><td>${record.designation}</td><td>${record.monthly_salary}</td>
                        <td>${record.paid_unpaid_status}</td><td>${record.paid_date || 'N/A'}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                salaryRecordsTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadStaffSalaryPdf(e.currentTarget.dataset.id)));
                salaryRecordsTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditStaffSalaryRecord(e.currentTarget.dataset.id)));
                salaryRecordsTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteStaffSalaryRecord(e.currentTarget.dataset.id)));
            }

            function showStaffSalaryListView() {
                staffSalaryListView.style.display = 'block';
                staffSalaryFormView.style.display = 'none';
                workplaceTitle.textContent = 'Staff Salary Management';
                renderStaffSalaryRecords();
            }

            function showStaffSalaryFormView(isEditing = false) {
                staffSalaryListView.style.display = 'none';
                staffSalaryFormView.style.display = 'block';
                if (!isEditing) {
                    staffSalaryForm.reset();
                    staffSalaryRecordIdInput.value = '';
                }
            }

            addNewSalaryButton.addEventListener('click', () => {
                showStaffSalaryFormView(false);
                workplaceTitle.textContent = 'Add New Salary Record';
            });

            staffSalaryForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(staffSalaryForm);
                const recordData = Object.fromEntries(formData.entries());

                if (staffSalaryRecordIdInput.value) {
                    const recordId = parseInt(staffSalaryRecordIdInput.value);
                    const index = staffSalaryRecords.findIndex(r => r.id === recordId);
                    if (index !== -1) {
                        staffSalaryRecords[index] = { ...staffSalaryRecords[index], ...recordData };
                    }
                } else {
                    recordData.id = staffSalaryRecords.length > 0 ? Math.max(...staffSalaryRecords.map(r => r.id)) + 1 : 1;
                    staffSalaryRecords.push(recordData);
                }
                showStaffSalaryListView();
            });

            function handleEditStaffSalaryRecord(id) {
                const record = staffSalaryRecords.find(r => r.id === parseInt(id));
                if (record) {
                    showStaffSalaryFormView(true);
                    workplaceTitle.textContent = `Edit Salary Record: ${record.name}`;
                    staffSalaryForm.reset();
                    for (const key in record) {
                        if (staffSalaryForm.elements[key]) {
                            const element = staffSalaryForm.elements[key];
                            if (element.type === 'radio') {
                                document.querySelector(`input[name="${key}"][value="${record[key]}"]`).checked = true;
                            } else {
                                element.value = record[key];
                            }
                        }
                    }
                }
            }

            function handleDeleteStaffSalaryRecord(id) {
                if (confirm('Are you sure you want to delete this salary record?')) {
                    staffSalaryRecords = staffSalaryRecords.filter(r => r.id !== parseInt(id));
                    renderStaffSalaryRecords();
                }
            }

            function handleDownloadStaffSalaryPdf(id) {
                const record = staffSalaryRecords.find(r => r.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Employee Details",
                        fields: [
                            { key: "Name", value: record.name || 'N/A' },
                            { key: "Designation", value: record.designation || 'N/A' },
                            { key: "Campus", value: record.campus || 'N/A' },
                            { key: "CNIC", value: record.cnic || 'N/A' },
                            { key: "Phone Number", value: record.phone_number || 'N/A' }
                        ]
                    },
                    {
                        heading: "Payment Details",
                        fields: [
                            { key: "Monthly Salary", value: `PKR ${record.monthly_salary || 0}` },
                            { key: "Deduction Amount", value: `PKR ${record.deduction || 0}` },
                            { key: "Net Payable", value: `PKR ${record.monthly_salary - record.deduction || 0}` },
                            { key: "Payment Status", value: record.paid_unpaid_status || 'Unpaid' },
                            { key: "Payment Date", value: record.paid_date || 'N/A' },
                            { key: "Payment Method", value: record.payment_method || 'N/A' },
                            { key: "Account Number", value: record.account_number || 'N/A' },
                            { key: "Advance Date", value: record.advance_date || 'N/A' }
                        ]
                    }
                ];

                generateStructuredPdf("Staff Salary Record", sections, `Salary_Record_${record.name}.pdf`);
            }

            // --- Transportation Functions (NEW) ---
            function renderTransportationRecords() {
                transportTbody.innerHTML = '';
                transportationRecords.forEach(record => {
                    const row = transportTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.vehicle}</td><td>${record.mode}</td><td>PKR ${record.payable}</td>
                        <td>${record.paid_unpaid_status}</td><td>${record.date}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                transportTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadTransportPdf(e.currentTarget.dataset.id)));
                transportTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditTransportRecord(e.currentTarget.dataset.id)));
                transportTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteTransportRecord(e.currentTarget.dataset.id)));
            }
            function showTransportationListView() { transportListView.style.display = 'block'; transportFormView.style.display = 'none'; workplaceTitle.textContent = 'Transportation Management'; renderTransportationRecords(); }
            function showTransportationFormView(isEditing = false) { transportListView.style.display = 'none'; transportFormView.style.display = 'block'; if (!isEditing) { transportForm.reset(); transportRecordIdInput.value = ''; } }
            addNewTransportButton.addEventListener('click', () => { showTransportationFormView(false); workplaceTitle.textContent = 'Add New Transport Record'; });
            transportForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(transportForm);
                const recordData = Object.fromEntries(formData.entries());
                if (transportRecordIdInput.value) { const recordId = parseInt(transportRecordIdInput.value); const index = transportationRecords.findIndex(r => r.id === recordId); if (index !== -1) transportationRecords[index] = { ...transportationRecords[index], ...recordData };
                } else { recordData.id = transportationRecords.length > 0 ? Math.max(...transportationRecords.map(r => r.id)) + 1 : 1; transportationRecords.push(recordData); }
                showTransportationListView();
            });
            function handleEditTransportRecord(id) {
                const record = transportationRecords.find(r => r.id === parseInt(id));
                if (record) { showTransportationFormView(true); workplaceTitle.textContent = `Edit Transport Record: ${record.vehicle}`; for (const key in record) { if (transportForm.elements[key]) { transportForm.elements[key].value = record[key]; } } }
            }
            function handleDeleteTransportRecord(id) { if (confirm('Are you sure you want to delete this transport record?')) { transportationRecords = transportationRecords.filter(r => r.id !== parseInt(id)); renderTransportationRecords(); } }
            function handleDownloadTransportPdf(id) {
                const record = transportationRecords.find(p => p.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Vehicle Information",
                        fields: [
                            { key: "Vehicle Identification", value: record.vehicle },
                            { key: "Mode of Transport", value: record.mode }
                        ]
                    },
                    {
                        heading: "Payment Details",
                        fields: [
                            { key: "Payable Amount", value: `PKR ${record.payable}` },
                            { key: "Advance Payment", value: `PKR ${record.advance || 0}` },
                            { key: "Date", value: record.date },
                            { key: "Payment Status", value: record.paid_unpaid_status }
                        ]
                    }
                ];

                generateStructuredPdf("Transportation Record", sections, `Transport_Record_${record.vehicle}.pdf`);
            }

            // --- Stationery Functions (NEW) ---
            function renderStationaryRecords() {
                stationaryTbody.innerHTML = '';
                stationaryRecords.forEach(record => {
                    const row = stationaryTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.campus}</td><td>${record.class}</td><td>${record.student_name}</td>
                        <td>${record.category}</td><td>${record.quntity}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                stationaryTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadStationaryPdf(e.currentTarget.dataset.id)));
                stationaryTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditStationaryRecord(e.currentTarget.dataset.id)));
                stationaryTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteStationaryRecord(e.currentTarget.dataset.id)));
            }
            function showStationaryListView() { stationaryListView.style.display = 'block'; stationaryFormView.style.display = 'none'; workplaceTitle.textContent = 'Books & Stationery'; renderStationaryRecords(); }
            function showStationaryFormView(isEditing = false) { stationaryListView.style.display = 'none'; stationaryFormView.style.display = 'block'; if (!isEditing) { stationaryForm.reset(); stationaryRecordIdInput.value = ''; } }
            addNewStationaryButton.addEventListener('click', () => { showStationaryFormView(false); workplaceTitle.textContent = 'Add New Stock Record'; });
            stationaryForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(stationaryForm);
                const recordData = Object.fromEntries(formData.entries());
                if (stationaryRecordIdInput.value) { const recordId = parseInt(stationaryRecordIdInput.value); const index = stationaryRecords.findIndex(r => r.id === recordId); if (index !== -1) stationaryRecords[index] = { ...stationaryRecords[index], ...recordData };
                } else { recordData.id = stationaryRecords.length > 0 ? Math.max(...stationaryRecords.map(r => r.id)) + 1 : 1; stationaryRecords.push(recordData); }
                showStationaryListView();
            });
            function handleEditStationaryRecord(id) {
                const record = stationaryRecords.find(r => r.id === parseInt(id));
                if (record) { showStationaryFormView(true); workplaceTitle.textContent = `Edit Stock Record: ${record.student_name}`; for (const key in record) { if (stationaryForm.elements[key]) { stationaryForm.elements[key].value = record[key]; } } }
            }
            function handleDeleteStationaryRecord(id) { if (confirm('Are you sure you want to delete this stock record?')) { stationaryRecords = stationaryRecords.filter(r => r.id !== parseInt(id)); renderStationaryRecords(); } }
            function handleDownloadStationaryPdf(id) {
                const record = stationaryRecords.find(p => p.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Stock Details",
                        fields: [
                            { key: "Campus", value: record.campus },
                            { key: "Class", value: record.class },
                            { key: "Student Name", value: record.student_name },
                            { key: "Category", value: record.category },
                            { key: "Quantity", value: record.quntity },
                            { key: "Price", value: `PKR ${record.price}` }
                        ]
                    }
                ];

                generateStructuredPdf("Books & Stationery Record", sections, `Stationery_Record_${record.student_name}.pdf`);
            }

            // --- Construction Functions (NEW) ---
            function renderConstructionRecords() {
                constructionTbody.innerHTML = '';
                constructionRecords.forEach(record => {
                    const row = constructionTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.purchase_id}</td><td>${record.material}</td><td>PKR ${record.payable_amount}</td>
                        <td>${record.paid_unpaid_status}</td><td>${record.advance_date}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                constructionTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadConstructionPdf(e.currentTarget.dataset.id)));
                constructionTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditConstructionRecord(e.currentTarget.dataset.id)));
                constructionTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteConstructionRecord(e.currentTarget.dataset.id)));
            }
            function showConstructionListView() { constructionListView.style.display = 'block'; constructionFormView.style.display = 'none'; workplaceTitle.textContent = 'Construction Payments'; renderConstructionRecords(); }
            function showConstructionFormView(isEditing = false) { constructionListView.style.display = 'none'; constructionFormView.style.display = 'block'; if (!isEditing) { constructionForm.reset(); constructionRecordIdInput.value = ''; } }
            addNewConstructionButton.addEventListener('click', () => { showConstructionFormView(false); workplaceTitle.textContent = 'Add New Construction Record'; });
            constructionForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(constructionForm);
                const recordData = Object.fromEntries(formData.entries());
                if (constructionRecordIdInput.value) { const recordId = parseInt(constructionRecordIdInput.value); const index = constructionRecords.findIndex(r => r.id === recordId); if (index !== -1) constructionRecords[index] = { ...constructionRecords[index], ...recordData };
                } else { recordData.id = constructionRecords.length > 0 ? Math.max(...constructionRecords.map(r => r.id)) + 1 : 1; constructionRecords.push(recordData); }
                showConstructionListView();
            });
            function handleEditConstructionRecord(id) {
                const record = constructionRecords.find(r => r.id === parseInt(id));
                if (record) { showConstructionFormView(true); workplaceTitle.textContent = `Edit Construction Record: ${record.purchase_id}`; for (const key in record) { if (constructionForm.elements[key]) { constructionForm.elements[key].value = record[key]; } } }
            }
            function handleDeleteConstructionRecord(id) { if (confirm('Are you sure you want to delete this construction record?')) { constructionRecords = constructionRecords.filter(r => r.id !== parseInt(id)); renderConstructionRecords(); } }
            function handleDownloadConstructionPdf(id) {
                const record = constructionRecords.find(p => p.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Purchase Details",
                        fields: [
                            { key: "Purchase ID", value: record.purchase_id },
                            { key: "Material", value: record.material },
                            { key: "Quantity", value: record.quntity },
                            { key: "Unit Price", value: `PKR ${record.unit_price}` },
                            { key: "Payable Amount", value: `PKR ${record.payable_amount}` }
                        ]
                    },
                    {
                        heading: "Payment Status",
                        fields: [
                            { key: "Payment Status", value: record.paid_unpaid_status },
                            { key: "Advance Date", value: record.advance_date || 'N/A' }
                        ]
                    }
                ];

                generateStructuredPdf("Construction Payment Record", sections, `Construction_Record_${record.purchase_id}.pdf`);
            }

            // --- Labor Payments Functions (NEW) ---
            function renderLaborRecords() {
                laborTbody.innerHTML = '';
                laborRecords.forEach(record => {
                    const row = laborTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.worker_name}</td><td>${record.work_type}</td><td>${record.days_worked}</td>
                        <td>PKR ${record.payable_amount}</td><td>${record.paid_unpaid_status}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                laborTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadLaborPdf(e.currentTarget.dataset.id)));
                laborTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditLaborRecord(e.currentTarget.dataset.id)));
                laborTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteLaborRecord(e.currentTarget.dataset.id)));
            }
            function showLaborListView() { laborListView.style.display = 'block'; laborFormView.style.display = 'none'; workplaceTitle.textContent = 'Labor Payment Records'; renderLaborRecords(); }
            function showLaborFormView(isEditing = false) { laborListView.style.display = 'none'; laborFormView.style.display = 'block'; if (!isEditing) { laborForm.reset(); laborRecordIdInput.value = ''; } }
            addNewLaborButton.addEventListener('click', () => { showLaborFormView(false); workplaceTitle.textContent = 'Add New Labor Record'; });
            laborForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(laborForm);
                const recordData = Object.fromEntries(formData.entries());
                if (laborRecordIdInput.value) { const recordId = parseInt(laborRecordIdInput.value); const index = laborRecords.findIndex(r => r.id === recordId); if (index !== -1) laborRecords[index] = { ...laborRecords[index], ...recordData };
                } else { recordData.id = laborRecords.length > 0 ? Math.max(...laborRecords.map(r => r.id)) + 1 : 1; laborRecords.push(recordData); }
                showLaborListView();
            });
            function handleEditLaborRecord(id) {
                const record = laborRecords.find(r => r.id === parseInt(id));
                if (record) { showLaborFormView(true); workplaceTitle.textContent = `Edit Labor Record: ${record.worker_name}`; for (const key in record) { if (laborForm.elements[key]) { laborForm.elements[key].value = record[key]; } } }
            }
            function handleDeleteLaborRecord(id) { if (confirm('Are you sure you want to delete this labor record?')) { laborRecords = laborRecords.filter(r => r.id !== parseInt(id)); renderLaborRecords(); } }
            function handleDownloadLaborPdf(id) {
                const record = laborRecords.find(p => p.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Worker Details",
                        fields: [
                            { key: "Worker Name", value: record.worker_name },
                            { key: "Work Type", value: record.work_type },
                            { key: "Days Worked", value: record.days_worked }
                        ]
                    },
                    {
                        heading: "Payment Details",
                        fields: [
                            { key: "Wage Amount (per day/total)", value: `PKR ${record.wage_amount}` },
                            { key: "Total Payable Amount", value: `PKR ${record.payable_amount}` },
                            { key: "Advance Salary", value: `PKR ${record.advance_salary || 0}` },
                            { key: "Net Amount Due", value: `PKR ${record.payable_amount - record.advance_salary}` },
                            { key: "Payment Status", value: record.paid_unpaid_status }
                        ]
                    }
                ];

                generateStructuredPdf("Labor Payment Record", sections, `Labor_Record_${record.worker_name}.pdf`);
            }

            // --- Furniture Functions (NEW) ---
            function renderFurnitureRecords() {
                furnitureTbody.innerHTML = '';
                furnitureRecords.forEach(record => {
                    const row = furnitureTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.repairing}</td><td>PKR ${record.material_cost}</td><td>PKR ${record.labor_cost}</td>
                        <td>PKR ${record.total_payable}</td><td>${record.paid_unpaid_status}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                furnitureTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadFurniturePdf(e.currentTarget.dataset.id)));
                furnitureTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditFurnitureRecord(e.currentTarget.dataset.id)));
                furnitureTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteFurnitureRecord(e.currentTarget.dataset.id)));
            }
            function showFurnitureListView() { furnitureListView.style.display = 'block'; furnitureFormView.style.display = 'none'; workplaceTitle.textContent = 'Furniture Management'; renderFurnitureRecords(); }
            function showFurnitureFormView(isEditing = false) { furnitureListView.style.display = 'none'; furnitureFormView.style.display = 'block'; if (!isEditing) { furnitureForm.reset(); furnitureRecordIdInput.value = ''; } }
            addNewFurnitureButton.addEventListener('click', () => { showFurnitureFormView(false); workplaceTitle.textContent = 'Add New Furniture Record'; });
            furnitureForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(furnitureForm);
                const recordData = Object.fromEntries(formData.entries());
                if (furnitureRecordIdInput.value) { const recordId = parseInt(furnitureRecordIdInput.value); const index = furnitureRecords.findIndex(r => r.id === recordId); if (index !== -1) furnitureRecords[index] = { ...furnitureRecords[index], ...recordData };
                } else { recordData.id = furnitureRecords.length > 0 ? Math.max(...furnitureRecords.map(r => r.id)) + 1 : 1; furnitureRecords.push(recordData); }
                showFurnitureListView();
            });
            function handleEditFurnitureRecord(id) {
                const record = furnitureRecords.find(r => r.id === parseInt(id));
                if (record) { showFurnitureFormView(true); workplaceTitle.textContent = `Edit Furniture Record: ${record.repairing}`; for (const key in record) { if (furnitureForm.elements[key]) { furnitureForm.elements[key].value = record[key]; } } }
            }
            function handleDeleteFurnitureRecord(id) { if (confirm('Are you sure you want to delete this furniture record?')) { furnitureRecords = furnitureRecords.filter(r => r.id !== parseInt(id)); renderFurnitureRecords(); } }
            function handleDownloadFurniturePdf(id) {
                const record = furnitureRecords.find(p => p.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Repair Details",
                        fields: [
                            { key: "Repairing Details", value: record.repairing },
                            { key: "Material Cost", value: `PKR ${record.material_cost}` },
                            { key: "Labor Cost", value: `PKR ${record.labor_cost}` },
                            { key: "Total Payable Amount", value: `PKR ${record.total_payable}` }
                        ]
                    },
                    {
                        heading: "Payment Status",
                        fields: [
                            { key: "Payment Status", value: record.paid_unpaid_status },
                            { key: "Advance Date", value: record.advance_date || 'N/A' }
                        ]
                    }
                ];

                generateStructuredPdf("Furniture Management Record", sections, `Furniture_Record_${record.repairing}.pdf`);
            }

            // --- Vendor Payments Functions (NEW) ---
            function renderVendorRecords() {
                vendorTbody.innerHTML = '';
                vendorRecords.forEach(record => {
                    const row = vendorTbody.insertRow();
                    row.innerHTML = `
                        <td>${record.name}</td><td>${record.category}</td><td>${record.contact}</td>
                        <td>PKR ${record.total_payable}</td><td>${record.paid_unpaid_status}</td>
                        <td class="list-actions">
                            <button class="btn-download" data-id="${record.id}"><i class="fas fa-file-pdf"></i> PDF</button>
                            <button class="btn-edit" data-id="${record.id}"><i class="fas fa-edit"></i> Edit</button>
                            <button class="btn-delete" data-id="${record.id}"><i class="fas fa-trash-alt"></i> Delete</button>
                        </td>`;
                });
                vendorTbody.querySelectorAll('.btn-download').forEach(b => b.addEventListener('click', e => handleDownloadVendorPdf(e.currentTarget.dataset.id)));
                vendorTbody.querySelectorAll('.btn-edit').forEach(b => b.addEventListener('click', e => handleEditVendorRecord(e.currentTarget.dataset.id)));
                vendorTbody.querySelectorAll('.btn-delete').forEach(b => b.addEventListener('click', e => handleDeleteVendorRecord(e.currentTarget.dataset.id)));
            }
            function showVendorListView() { vendorListView.style.display = 'block'; vendorFormView.style.display = 'none'; workplaceTitle.textContent = 'Vendor Payments'; renderVendorRecords(); }
            function showVendorFormView(isEditing = false) { vendorListView.style.display = 'none'; vendorFormView.style.display = 'block'; if (!isEditing) { vendorForm.reset(); vendorRecordIdInput.value = ''; } }
            addNewVendorButton.addEventListener('click', () => { showVendorFormView(false); workplaceTitle.textContent = 'Add New Vendor Record'; });
            vendorForm.addEventListener('submit', function(event) {
                event.preventDefault();
                const formData = new FormData(vendorForm);
                const recordData = Object.fromEntries(formData.entries());
                if (vendorRecordIdInput.value) { const recordId = parseInt(vendorRecordIdInput.value); const index = vendorRecords.findIndex(r => r.id === recordId); if (index !== -1) vendorRecords[index] = { ...vendorRecords[index], ...recordData };
                } else { recordData.id = vendorRecords.length > 0 ? Math.max(...vendorRecords.map(r => r.id)) + 1 : 1; vendorRecords.push(recordData); }
                showVendorListView();
            });
            function handleEditVendorRecord(id) {
                const record = vendorRecords.find(r => r.id === parseInt(id));
                if (record) { showVendorFormView(true); workplaceTitle.textContent = `Edit Vendor Record: ${record.name}`; for (const key in record) { if (vendorForm.elements[key]) { vendorForm.elements[key].value = record[key]; } } }
            }
            function handleDeleteVendorRecord(id) { if (confirm('Are you sure you want to delete this vendor record?')) { vendorRecords = vendorRecords.filter(r => r.id !== parseInt(id)); renderVendorRecords(); } }
            function handleDownloadVendorPdf(id) {
                const record = vendorRecords.find(p => p.id === parseInt(id));
                if (!record) { alert("Record not found for PDF generation."); return; }

                const sections = [
                    {
                        heading: "Vendor Details",
                        fields: [
                            { key: "Vendor ID", value: record.vendor_id },
                            { key: "Name", value: record.name },
                            { key: "Category", value: record.category },
                            { key: "Contact", value: record.contact }
                        ]
                    },
                    {
                        heading: "Payment Details",
                        fields: [
                            { key: "Total Payable Amount", value: `PKR ${record.total_payable}` },
                            { key: "Payment Status", value: record.paid_unpaid_status },
                            { key: "Advance Date", value: record.advance_date || 'N/A' },
                            { key: "Paid Date", value: record.paid_date || 'N/A' }
                        ]
                    }
                ];

                generateStructuredPdf("Vendor Payment Record", sections, `Vendor_Record_${record.name}.pdf`);
            }

            // --- Image Preview Logic ---
            if (studentPicInput) {
                studentPicInput.addEventListener('change', function(event) {
                    const file = event.target.files[0];
                    if (file) { const reader = new FileReader(); reader.onload = function(e) { studentPicPreview.innerHTML = `<img src="${e.target.result}" alt="Student Picture">`; }; reader.readAsDataURL(file);
                    } else { studentPicPreview.innerHTML = `<span>No Image</span>`; }
                });
            }

            // Initial setup on page load
            document.getElementById('dashboard-content').classList.add('active');
            // Populate lists on initial load
            renderGRRecords();
            renderStudentProfiles();
            renderTeacherProfiles();
            renderStaffSalaryRecords();
            renderTransportationRecords();
            renderStationaryRecords();
            renderConstructionRecords();
            renderFurnitureRecords();
            renderLaborRecords();
            renderVendorRecords();
        });
    </script>

</body>
</html>
