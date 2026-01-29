<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dip Tarafder | Dashboard</title>
    <link href="https://fonts.googleapis.com/css?family=Pacifico:400|Poppins:300,400,600,700" rel="stylesheet">
    <style>
        :root {
            --primary: #d22948;
            --bg-dark: #121212;
            --sidebar-bg: #1a1a1a;
            --card-bg: #262626;
            --text-main: #ffffff;
            --sidebar-width: 260px;
        }

        body {
            margin: 0;
            font-family: 'Poppins', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-main);
            display: flex; /* Creates the side-by-side layout */
        }

        /* --- SIDEBAR STYLE --- */
        .sidebar {
            width: var(--sidebar-width);
            height: 100vh;
            background: var(--sidebar-bg);
            position: fixed;
            display: flex;
            flex-direction: column;
            padding: 30px 20px;
            border-right: 1px solid #333;
        }

        .sidebar-logo {
            font-family: 'Pacifico', cursive;
            font-size: 1.5rem;
            color: var(--primary);
            margin-bottom: 50px;
            text-align: center;
        }

        .nav-links {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .nav-links a {
            color: #aaa;
            text-decoration: none;
            font-weight: 500;
            padding: 12px 15px;
            border-radius: 8px;
            transition: 0.3s;
            display: flex;
            align-items: center;
        }

        .nav-links a:hover, .nav-links a.active {
            background: var(--primary);
            color: white;
        }

        /* --- MAIN CONTENT STYLE --- */
        .main-content {
            margin-left: var(--sidebar-width); /* Push content to the right */
            width: 100%;
            padding: 40px;
        }

        .hero-banner {
            background: linear-gradient(45deg, rgba(210, 41, 72, 0.2), transparent), var(--card-bg);
            padding: 60px;
            border-radius: 20px;
            border: 1px solid #444;
            margin-bottom: 40px;
        }

        .profile-card {
            display: flex;
            gap: 30px;

}