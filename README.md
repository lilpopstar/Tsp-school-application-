<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TSP School Scholarship Application</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(to right, #74ebd5, #9face6);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      min-height: 100vh;
      margin: 0;
      overflow-x: hidden;
    }
    .form-container {
      background: white;
      padding: 30px;
      border-radius: 15px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.2);
      width: 100%;
      max-width: 600px;
      position: relative;
      overflow: hidden;
    }
    .form-container h2 {
      text-align: center;
      margin-bottom: 20px;
      color: #2c3e50;
    }
    .form-group {
      margin-bottom: 15px;
    }
    label {
      display: block;
      margin-bottom: 6px;
      font-weight: bold;
      color: #333;
    }
    input, textarea, select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 8px;
      font-size: 14px;
    }
    input[type="file"] {
      border: none;
    }
    textarea {
      resize: vertical;
      min-height: 80px;
    }
    button {
      width: 100%;
      padding: 14px;
      background: #4CAF50;
      border: none;
      border-radius: 8px;
      color: white;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      transition: background 0.3s ease;
    }
    button:hover {
      background: #45a049;
    }
    .note {
      margin-top: 12px;
      font-size: 14px;
      text-align: center;
      color: #555;
    }

    /* Success Modal */
    .success-modal {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, 100%);
      background: linear-gradient(135deg, #f093fb, #f5576c, #4facfe);
      background-size: 400% 400%;
      padding: 30px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.4);
      text-align: center;
      z-index: 999;
      transition: transform 0.7s ease-out, opacity 0.7s ease-out;
      opacity: 0;
      color: white;
      animation: gradientBG 10s ease infinite;
    }
    .success-modal.show {
      transform: translate(-50%, -50%);
      opacity: 1;
    }
    .success-modal .tick {
      font-size: 70px;
      margin-bottom: 20px;
      animation: bounce 0.7s ease forwards;
    }
    .success-modal h3 {
      margin-bottom: 10px;
      font-size: 24px;
    }
    .success-modal p {
      font-size: 16px;
      line-height: 1.4;
    }

    /* Bounce animation */
    @keyframes bounce {
      0% { transform: scale(0); }
      60% { transform: scale(1.2); }
      100% { transform: scale(1); }
    }

    /* Gradient background animation */
    @keyframes gradientBG {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* Confetti canvas */
    #confetti {
      position: fixed;
      top: 0;
      left: 0;
      pointer-events: none;
      width: 100%;
      height: 100%;
      z-index: 1000;
    }

  </style>
</head>
<body>
  <div class="form-container">
    <h2>🎓 TSP School Scholarship Application</h2>
    <form id="scholarshipForm" action="https://api.web3forms.com/submit" method="POST" enctype="multipart/form-data">
      <!-- Web3Forms Access Key -->
      <input type="hidden" name="access_key" value="8a836c1a-f3ac-466e-aa40-b13c48488550">

      <div class="form-group">
        <label for="fullname">Full Name</label>
        <input type="text" id="fullname" name="fullname" required>
      </div>

      <div class="form-group">
        <label for="email">Email Address</label>
        <input type="email" id="email" name="email" required>
      </div>

      <div class="form-group">
        <label for="phone">Phone Number</label>
        <input type="tel" id="phone" name="phone" required>
      </div>

      <div class="form-group">
        <label for="dob">Date of Birth</label>
        <input type="date" id="dob" name="dob" required>
      </div>

      <div class="form-group">
        <label for="program">Program of Study</label>
        <select id="program" name="program" required>
          <option value="">-- Select Program --</option>
          <option value="science">Science</option>
          <option value="arts">Arts</option>
          <option value="business">Business</option>
          <option value="engineering">Engineering</option>
        </select>
      </div>

      
      <div class="form-group">
        <label for="message">Why do you deserve this scholarship?</label>
        <textarea id="message" name="message" required></textarea>
      </div>

      <button type="submit">Submit to TSP School</button>
      <div class="note">📌 Click the submission button above</div>
    </form>
  </div>

  <!-- Success Modal -->
  <div class="success-modal" id="successModal">
    <div class="tick">✔️</div>
    <h3>Congratulations!</h3>
    <p>Your application has been successfully submitted.<br>
    Please wait for a letter to call you to attend classes.<br>
    Thank you for your submission.</p>
  </div>

  <!-- Confetti Canvas -->
  <canvas id="confetti"></canvas>

  <script>
    const form = document.getElementById('scholarshipForm');
    const modal = document.getElementById('successModal');
    const confettiCanvas = document.getElementById('confetti');
    const ctx = confettiCanvas.getContext('2d');
    confettiCanvas.width = window.innerWidth;
    confettiCanvas.height = window.innerHeight;

    let confettiParticles = [];

    function createConfetti() {
      for(let i=0;i<150;i++){
        confettiParticles.push({
          x: Math.random()*window.innerWidth,
          y: Math.random()*window.innerHeight-100,
          r: Math.random()*6+4,
          d: Math.random()*20+10,
          color: `hsl(${Math.random()*360}, 100%, 50%)`,
          tilt: Math.random()*10-10
        });
      }
    }

    function drawConfetti() {
      ctx.clearRect(0,0,window.innerWidth,window.innerHeight);
      confettiParticles.forEach(p => {
        ctx.beginPath();
        ctx.lineWidth = p.r/2;
        ctx.strokeStyle = p.color;
        ctx.moveTo(p.x + p.tilt + p.r/4, p.y);
        ctx.lineTo(p.x + p.tilt, p.y + p.tilt + p.r/4);
        ctx.stroke();
      });
      updateConfetti();
    }

    function updateConfetti(){
      confettiParticles.forEach(p=>{
        p.y += 2;
        p.tilt += 0.5;
        if(p.y>window.innerHeight){p.y=-10;p.x=Math.random()*window.innerWidth;}
      });
    }

    function startConfetti() {
      createConfetti();
      (function animloop(){
        drawConfetti();
        requestAnimationFrame(animloop);
      })();
    }

    form.addEventListener('submit', function(e) {
      e.preventDefault();
      const formData = new FormData(form);
      fetch(form.action, {
        method: 'POST',
        body: formData
      })
      .then(response=>response.json())
      .then(data=>{
        modal.classList.add('show');
        startConfetti();
        form.reset();
        setTimeout(() => {
          modal.classList.remove('show');
          confettiParticles = [];
          ctx.clearRect(0,0,window.innerWidth,window.innerHeight);
        }, 7000);
      })
      .catch(err=>{
        alert('Error submitting the form. Please try again.');
        console.error(err);
      });
    });
  </script>
</body>
</html>
