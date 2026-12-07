# Ex08 CAMU Schedule using Bootstrap
## Date:07-12-2026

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
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">
                CAMU Schedule
            </a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container mt-5">

        <h2 class="text-center text-primary mb-4">
            Class Timetable
        </h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center align-middle">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>12:00 - 1:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>Physics</td>
                        <td rowspan="5" class="table-warning fw-bold">
                            Lunch Break
                        </td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>DSA</td>
                        <td>Python</td>
                        <td>Electronics</td>
                        <td>Mathematics</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>Physics</td>
                        <td>DSA</td>
                        <td>English</td>
                        <td>Python Lab</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Mathematics</td>
                        <td>Electronics</td>
                        <td>Python</td>
                        <td>DSA</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>English</td>
                        <td>Physics</td>
                        <td>DSA</td>
                        <td>Electronics Lab</td>
                    </tr>
                </tbody>

            </table>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center p-3 mt-5">
        <p class="mb-0">
            © 2026 CAMU Schedule | Designed by Harish Amal S.
        </p>
    </footer>

</body>
</html>
```

## OUTPUT:

<img width="1915" height="888" alt="image" src="https://github.com/user-attachments/assets/65400128-c66d-4e43-9e1a-bda4cd8bebbf" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
