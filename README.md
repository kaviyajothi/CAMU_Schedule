# Ex08 CAMU Schedule using Bootstrap
## Date:19/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Campus Timetable</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-body-tertiary">

    <!-- Navigation -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">

            <a class="navbar-brand fw-bold" href="/">
                CAMPUS <span class="text-warning">TIMETABLE</span>
            </a>

            <button class="navbar-toggler" type="button"
                    data-bs-toggle="collapse"
                    data-bs-target="#campusNav">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="campusNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="/">Weekly Schedule</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#timetable">My Classes</a>
                    </li>
                </ul>
            </div>

        </div>
    </nav>

    <!-- Page Heading -->
    <header class="container text-center py-5">

        <span class="badge text-bg-warning mb-3">
            ACADEMIC PLANNER
        </span>

        <h1 class="display-5 fw-bold text-dark">
            My Weekly Schedule
        </h1>

        <p class="lead text-secondary mb-0">
            Plan your week. Stay organized. Keep learning.
        </p>

    </header>

    <!-- Timetable Section -->
    <main class="container pb-5" id="timetable">

        <div class="d-flex flex-wrap justify-content-between align-items-center gap-2 mb-3">

            <h2 class="h4 fw-bold mb-0">
                Class Overview
            </h2>

            <span class="badge rounded-pill text-bg-success">
                Monday – Friday
            </span>

        </div>

        <div class="table-responsive shadow-sm rounded">

            <table class="table table-bordered table-striped table-hover align-middle text-center mb-0">

                <thead class="table-dark">
                    <tr>
                        <th>Period</th>
                        <th>Monday</th>
                        <th>Tuesday</th>
                        <th>Wednesday</th>
                        <th>Thursday</th>
                        <th>Friday</th>
                    </tr>
                </thead>

                <tbody>

                    <tr>
                        <th class="table-secondary">08:45 – 09:45</th>
                        <td>Computer Networks</td>
                        <td>Statistics</td>
                        <td>Java</td>
                        <td>Computer Networks</td>
                        <td>Communication Skills</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">09:45 – 10:45</th>
                        <td>Java</td>
                        <td>Web Technology</td>
                        <td>Statistics</td>
                        <td>Python Lab</td>
                        <td>Java</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">10:45 – 11:00</th>
                        <td colspan="5" class="table-warning fw-semibold">
                            Short Break
                        </td>
                    </tr>

                    <tr>
                        <th class="table-secondary">11:00 – 12:00</th>
                        <td>Web Technology</td>
                        <td>Java</td>
                        <td>Computer Networks</td>
                        <td>Statistics</td>
                        <td>Web Technology</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">12:00 – 01:00</th>
                        <td>Statistics</td>
                        <td>Computer Networks</td>
                        <td>Web Technology</td>
                        <td>Communication Skills</td>
                        <td>Python Lab</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">01:00 – 02:00</th>
                        <td colspan="5" class="table-info fw-semibold">
                            Lunch Break
                        </td>
                    </tr>

                    <tr>
                        <th class="table-secondary">02:00 – 03:00</th>
                        <td>Python Lab</td>
                        <td>Communication Skills</td>
                        <td>Project Work</td>
                        <td>Java</td>
                        <td>Project Work</td>
                    </tr>

                </tbody>

            </table>

        </div>

        <!-- Reminder -->
        <div class="alert alert-info mt-4 mb-0" role="note">
            <strong>Reminder:</strong>
            Check your class updates regularly and be prepared for each session.
        </div>

    </main>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-4">

        <p class="mb-1 fw-semibold">
            Designed by Student Name
        </p>

        <small class="text-white-50">
            Campus Timetable | Academic Schedule
        </small>

    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```


## OUTPUT:
<img width="1912" height="947" alt="image" src="https://github.com/user-attachments/assets/706e9631-d72b-4072-9293-3bd3cf0cf049" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
