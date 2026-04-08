<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Practical 10 - Maithali Yadav</title>
    <style>
        /* General Page Styling */
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            background-color: #f4f7f6; 
            margin: 0; 
            padding: 20px; 
        }

        /* Container to keep content neat */
        .main-container { 
            max-width: 900px; 
            margin: auto; 
            background: #ffffff; 
            padding: 30px; 
            border-radius: 10px; 
            box-shadow: 0 4px 8px rgba(0,0,0,0.1); 
        }

        /* Student Information Header */
        header { 
            text-align: center; 
            border-bottom: 3px solid #0056b3; 
            margin-bottom: 30px; 
            padding-bottom: 10px; 
        }
        h1 { margin: 0; color: #333; }
        h2 { margin: 5px 0; color: #555; }
        h3 { margin: 5px 0; color: #777; }

        /* Section Styling */
        .section { margin-bottom: 40px; }
        .section-title { 
            background: #0056b3; 
            color: white; 
            padding: 10px; 
            border-radius: 5px; 
            font-size: 1.2em;
            margin-bottom: 15px;
        }

        /* Iframe Styling */
        iframe { 
            width: 100%; 
            border: 2px solid #ddd; 
            border-radius: 8px; 
        }
    </style>
</head>
<body>

<div class="main-container">
    <!-- Student Details -->
    <header>
        <h1>Maithali Yadav</h1>
        <h2>USN: CS25153</h2>
        <h3>Section: C</h3>
        <p><strong>Practical No. 10:</strong> Demonstrating Iframes, Maps, and External Pages</p>
    </header>

    <!-- Part 1: Embedding a Google Map -->
    <div class="section">
        <div class="section-title">1. Embedded Google Map</div>
        <p>This iframe displays a live interactive map:</p>
        <iframe 
            src="https://google.com" 
            height="350" 
            allowfullscreen="" 
            loading="lazy">
        </iframe>
    </div>

    <!-- Part 2: Embedding an External Webpage -->
    <div class="section">
        <div class="section-title">2. Embedded External Webpage</div>
        <p>This iframe displays the Wikipedia page for HTML content:</p>
        <iframe 
            src="https://wikipedia.org" 
            height="500" 
            title="External Website">
            <p>Your browser does not support iframes.</p>
        </iframe>
    </div>

    <!-- Footer Note -->
    <footer style="text-align: center; color: #888; font-size: 0.9em; margin-top: 20px;">
        &copy; 2024 Practical Assignment - Web Technology Lab
    </footer>
</div>

</body>
</html>
