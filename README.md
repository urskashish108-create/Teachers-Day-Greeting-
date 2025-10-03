# Teachers-Day-Greeting-
Wishes for my teachers 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Happy Teachers' Day 💻✨</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      text-align: center;
      color: #333;
      overflow: hidden;
    }
    .container {
      max-width: 600px;
      background: rgba(255, 255, 255, 0.8);
      padding: 2rem;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      animation: fadeIn 1.5s ease;
    }
    input {
      padding: 10px;
      font-size: 1rem;
      border: none;
      border-radius: 8px;
      width: 80%;
      margin-top: 1rem;
    }
    button {
      margin-top: 1rem;
      padding: 10px 20px;
      font-size: 1rem;
      background-color: #ff7e5f;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.3s;
    }
    button:hover {
      background-color: #eb5e34;
    }
    .code-box {
      font-family: 'Courier New', monospace;
      background: #f4f4f4;
      border-radius: 10px;
      padding: 1rem;
      margin-top: 1.5rem;
      text-align: left;
      white-space: pre-wrap;
      overflow-x: auto;
      display: none;
    }
    .greeting {
      display: none;
      font-size: 1.3rem;
      margin-top: 1.5rem;
      animation: fadeInUp 1.5s ease;
    }
    @keyframes fadeIn {
      from {opacity: 0; transform: scale(0.95);}
      to {opacity: 1; transform: scale(1);}
    }
    @keyframes fadeInUp {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>💻 Happy Teachers' Day! ✨</h1>
    <p>Enter your name to see your surprise 👇</p>
    <input type="text" id="nameInput" placeholder="Type your name..." />
    <button onclick="showMessage()">Show Greeting</button>

    <div class="code-box" id="codeBox"></div>
    <div class="greeting" id="greeting"></div>
  </div>

  <script>
    function typeCode(element, code, callback) {
      let i = 0;
      element.style.display = 'block';
      let interval = setInterval(() => {
        element.textContent = code.substring(0, i++);
        if (i > code.length) {
          clearInterval(interval);
          callback();
        }
      }, 40);
    }

    function showMessage() {
      const name = document.getElementById('nameInput').value.trim();
      if (!name) return alert('Please enter your name 😊');
      const codeBox = document.getElementById('codeBox');
      const greeting = document.getElementById('greeting');

      const code = `public class TeachersDay {\n    public static void main(String[] args) {\n        System.out.println("Happy Teachers' Day ${name}!");\n    }\n}`;
      
      codeBox.textContent = '';
      greeting.style.display = 'none';

      typeCode(codeBox, code, () => {
        greeting.innerHTML = `
          <strong>Happy Teachers' Day ${name} 🎉</strong><br>
          With Lots of Love and Respect, <br>
          Your Student <b>Kashish Urs ❤️</b>
        `;
        greeting.style.display = 'block';
      });
    }
  </script>
</body>
</html>
