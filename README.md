<!DOCTYPE html>
<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Unicode to Anuscript Converter</title>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 20px auto; padding: 20px; line-height: 1.6; }
        .developer { font-size: 1.5rem; text-align: center; margin-bottom: 20px; }
        textarea { width: 100%; height: 150px; margin-bottom: 10px; padding: 10px; border: 1px solid #ccc; border-radius: 4px; }
        .convert-btn { 
            background-color: #28a745; 
            color: white; 
            padding: 12px 24px; 
            border: none; 
            border-radius: 4px; 
            cursor: pointer; 
            font-size: 16px; 
            font-weight: bold;
            display: block;
            width: 100%;
        }
        .convert-btn:hover { background-color: #218838; }
        label { font-weight: bold; display: block; margin-top: 10px; }
    </style>
</head>
<body>

    <div class="developer"><strong>Developer: Shiva</strong></div>

    <label for="unicodeInput">Paste Unicode Telugu Text Here:</label>
    <textarea id="unicodeInput" placeholder="ఉదాహరణ: తెలుగు..."></textarea>

    <button class="convert-btn" onclick="convertText()">Unicode to Non-Unicode Converter</button>

    <label for="nonUnicodeOutput">Converted Text (Anuscript Compatible):</label>
    <textarea id="nonUnicodeOutput" readonly placeholder="Output will appear here..."></textarea>

    <script>
        function convertText() {
            let input = document.getElementById('unicodeInput').value;
            
            // This is a simplified mapping logic. 
            // Real Anuscript conversion requires a deep lookup table for glyph IDs.
            let output = input;

            // Basic demonstration of character replacement logic
            // In a production environment, you would include a full mapping object here.
            const map = {
                "అ": "a", "ఆ": "A", "ఇ": "i", "ఈ": "I",
                "క": "ka", "కా": "kA", "కి": "ki", "కీ": "kI"
                // Add full Anuscript mapping codes here
            };

            // Process the conversion (Example logic)
            Object.keys(map).forEach(key => {
                let reg = new RegExp(key, 'g');
                output = output.replace(reg, map[key]);
            });

            document.getElementById('nonUnicodeOutput').value = output;
        }
    </script>

</body>
</html>
