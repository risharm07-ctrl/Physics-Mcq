<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Free MCQ Test Platform</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      margin: 0;
      padding: 0;
    }
    .container {
      max-width: 700px;
      margin: 30px auto;
      background: #ffffff;
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    }
    h1, h2 {
      text-align: center;
    }
    .hidden {
      display: none;
    }
    input[type=text], input[type=email] {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      padding: 10px 20px;
      background: #2563eb;
      color: white;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      font-size: 16px;
    }
    button:hover {
      background: #1e40af;
    }
    .question {
      margin: 20px 0;
    }
    .option {
      padding: 10px;
      margin: 8px 0;
      border: 1px solid #ccc;
      border-radius: 6px;
      cursor: pointer;
    }
    .option:hover {
      background: #eef2ff;
    }
    .correct {
      background: #dcfce7;
      border-color: #22c55e;
    }
    .wrong {
      background: #fee2e2;
      border-color: #ef4444;
    }
    .answer {
      margin-top: 10px;
      color: #16a34a;
      font-weight: bold;
    }
  </style>
</head>
<body><div class="container" id="enroll">
  <h1>Free MCQ Test</h1>
  <p style="text-align:center">Enroll to start the test</p>
  <input type="text" id="name" placeholder="Your Name" required>
  <input type="email" id="email" placeholder="Your Email" required>
  <button onclick="startTest()">Start Test</button>
</div><div class="container hidden" id="test">
  <h2 id="welcome"></h2>  <div class="question">
    <p><b>1. What is the SI unit of force?</b></p>
    <div class="option" onclick="checkAnswer(this, false)">Dyne</div>
    <div class="option" onclick="checkAnswer(this, true)">Newton</div>
    <div class="option" onclick="checkAnswer(this, false)">Joule</div>
    <div class="option" onclick="checkAnswer(this, false)">Watt</div>
    <div class="answer hidden">✔ Correct Answer: Newton</div>
  </div>  <div class="question">
    <p><b>2. Which law explains action and reaction?</b></p>
    <div class="option" onclick="checkAnswer(this, false)">First law</div>
    <div class="option" onclick="checkAnswer(this, false)">Second law</div>
    <div class="option" onclick="checkAnswer(this, true)">Third law</div>
    <div class="option" onclick="checkAnswer(this, false)">Law of gravitation</div>
    <div class="answer hidden">✔ Correct Answer: Newton's Third Law</div>
  </div></div><script>
  function startTest() {
    const name = document.getElementById('name').value;
    const email = document.getElementById('email').value;

    if (name === '' || email === '') {
      alert('Please fill all fields');
      return;
    }

    document.getElementById('enroll').classList.add('hidden');
    document.getElementById('test').classList.remove('hidden');
    document.getElementById('welcome').innerText = `Welcome, ${name}!`;
  }

  function checkAnswer(element, isCorrect) {
    const options = element.parentElement.querySelectorAll('.option');
    const answer = element.parentElement.querySelector('.answer');

    options.forEach(opt => opt.onclick = null);

    if (isCorrect) {
      element.classList.add('correct');
    } else {
      element.classList.add('wrong');
      answer.classList.remove('hidden');
    }
  }
</script></body>
</html>