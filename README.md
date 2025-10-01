# new-inv1<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Investments & Business Nested Folders</title>
  <style>
    body {
      background: #f7fafc;
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      color: #223559;
    }
    .main-title {
      text-align: center;
      font-size: 1.5em;
      font-weight: 600;
      margin-top: 24px;
      color: #295bb6;
    }
    .display-bar {
      margin: 28px auto 24px auto;
      width: 84%;
      text-align: center;
      border: 2px solid #5ba9d5;
      border-radius: 7px;
      background: #f6fdfe;
      padding: 17px 0;
      color: #284067;
      font-size: 1.2em;
      font-weight: 500;
    }
    .sections-container {
      display: flex;
      justify-content: space-around;
      align-items: flex-start;
      gap: 38px;
      width: 90%;
      margin: 22px auto 0 auto;
      padding-bottom: 30px;
      flex-wrap: wrap;
    }
    .section-box {
      background: #fcfdff;
      border: 2px solid #82bfe8;
      border-radius: 10px;
      min-width: 325px;
      max-width: 360px;
      padding: 30px 18px 18px 18px;
      box-shadow: 0 2px 14px #daeefd70;
      cursor: pointer;
      transition: box-shadow 0.3s ease;
    }
    .section-box:hover {
      box-shadow: 0 6px 22px #9dc8efb0;
    }
    .section-title {
      background: #56a6df;
      color: #fff;
      font-size: 1.3em;
      font-weight: 600;
      padding: 12px 0;
      border-radius: 8px;
      text-align: center;
      margin-bottom: 18px;
    }
    .folder-list {
      list-style-type: none;
      padding-left: 0;
      max-width: 360px;
      margin: 0 auto 20px auto;
    }
    .folder-list li {
      background: #eaf4fc;
      margin: 10px 0;
      padding: 12px 20px;
      border-radius: 8px;
      cursor: pointer;
      border: 1px solid #5ba9d5;
      color: #295bb6;
      font-weight: 600;
      transition: background-color 0.3s ease;
      text-align: center;
    }
    .folder-list li:hover {
      background-color: #5ba9d5;
      color: white;
    }
    .container {
      max-width: 900px;
      margin: 20px auto;
    }
    .back-button {
      display: block;
      margin: 25px auto 0 auto;
      background-color: white;
      color: #0288d1;
      border: 3px solid #03a9f4;
      cursor: pointer;
      font-size: 18px;
      border-radius: 12px;
      font-weight: bold;
      padding: 12px 50px;
      box-shadow: 2px 2px 8px rgba(3,169,244,0.3);
      transition: background-color 0.3s ease, color 0.3s ease;
      text-align: center;
      width: 220px;
      text-decoration: none;
    }
    .back-button:hover {
      background-color: #03a9f4;
      color: white;
      box-shadow: 2px 2px 12px rgba(3,169,244,0.7);
    }
    form {
      max-width: 360px;
      margin: 0 auto 30px auto;
    }
    label {
      display: block;
      margin-bottom: 8px;
      font-weight: 600;
      color: #01579b;
      text-align: left;
    }
    input[type="text"], input[type="email"], input[type="tel"], textarea {
      width: 100%;
      padding: 10px;
      margin-bottom: 16px;
      border: 2px solid #03a9f4;
      border-radius: 6px;
      font-size: 16px;
      box-sizing: border-box;
      resize: vertical;
    }
    input[type="text"]:focus, input[type="email"]:focus, input[type="tel"]:focus, textarea:focus {
      border-color: #0288d1;
      outline: none;
    }
    button.submit-btn {
      background-color: #285b88;
      color: white;
      border: none;
      border-radius: 8px;
      padding: 12px 30px;
      font-size: 1.1em;
      font-weight: 700;
      cursor: pointer;
      width: 100%;
      transition: background-color 0.3s ease;
    }
    button.submit-btn:hover {
      background-color: #1d416e;
    }
  </style>
  <script>
    // Global variables to track states
    let currentMainSection = null;  // 'investmentSection' or 'businessSection'
    let currentSubFolder = null;    // Subfolder section id string

    function showDashboard() {
      document.getElementById('dashboard').style.display = 'flex';
      document.getElementById('investmentSection').style.display = 'none';
      document.getElementById('businessSection').style.display = 'none';
      if (currentSubFolder) {
        document.getElementById(currentSubFolder).style.display = 'none';
        currentSubFolder = null;
      }
      currentMainSection = null;
      window.scrollTo(0,0);
    }

    function showMainSection(sectionId) {
      document.getElementById('dashboard').style.display = 'none';
      document.getElementById('investmentSection').style.display = 'none';
      document.getElementById('businessSection').style.display = 'none';

      if(currentSubFolder) {
        document.getElementById(currentSubFolder).style.display = 'none';
        currentSubFolder = null;
      }
      document.getElementById(sectionId).style.display = 'block';
      currentMainSection = sectionId;
      window.scrollTo(0,0);
    }

    function openSubFolder(folderId) {
      // Hide previously opened subfolder if any
      if(currentSubFolder) {
        document.getElementById(currentSubFolder).style.display = 'none';
      }
      document.getElementById(folderId).style.display = 'block';
      currentSubFolder = folderId;
      window.scrollTo(0,0);
    }

    function backToMainSection() {
      if(currentSubFolder) {
        document.getElementById(currentSubFolder).style.display = 'none';
        currentSubFolder = null;
      }
      if(currentMainSection) {
        document.getElementById(currentMainSection).style.display = 'block';
      }
      window.scrollTo(0,0);
    }

    function handleSubmit(event, folderName) {
      event.preventDefault();
      const form = event.target;
      const name = form.name.value.trim();
      const email = form.email.value.trim();
      const phone = form.phone.value.trim();
      const message = form.message.value.trim();

      if(!name || !email || !phone || !message) {
        alert('Please fill all fields.');
        return;
      }
      const phoneNumber = '8977143043';
      const msg = `Name: ${name}%0AEmail: ${email}%0APhone: ${phone}%0AFolder: ${folderName}%0AMessage: ${encodeURIComponent(message)}`;
      const url = `https://wa.me/${phoneNumber}?text=${msg}`;
      window.open(url, '_blank');
      form.reset();
    }
  </script>
</head>
<body>
  <div class="main-title">Investments & Business</div>
  <div class="display-bar">Add display</div>

  <!-- Dashboard with Investment and Business -->
  <div id="dashboard" class="sections-container">
    <div class="section-box" onclick="showMainSection('investmentSection')">
      <div class="section-title">Investment</div>
      <div class="steps-list">
        &darr; open<br>
        <span class="branch-title">- Gold, Silver, Real Estate, Business, Others</span>
      </div>
    </div>
    <div class="section-box" onclick="showMainSection('businessSection')">
      <div class="section-title">Business</div>
      <div class="steps-list">
        &darr; open<br>
        <span class="branch-title">- Document Service, Business</span>
      </div>
    </div>
  </div>

  <!-- Investment Section -->
  <div id="investmentSection" class="container" style="display:none;">
    <h2>Investment Section</h2>
    <ul class="folder-list">
      <li onclick="openSubFolder('goldFolder')">Gold</li>
      <li onclick="openSubFolder('silverFolder')">Silver</li>
      <li onclick="openSubFolder('realEstateFolder')">Real Estate</li>
      <li onclick="openSubFolder('businessFolder')">Business</li>
      <li onclick="openSubFolder('othersFolder')">Others</li>
    </ul>
    <button class="back-button" onclick="showDashboard()">Back to Dashboard</button>
  </div>

  <!-- Business Section -->
  <div id="businessSection" class="container" style="display:none;">
    <h2>Business Section</h2>
    <ul class="folder-list">
      <li onclick="openSubFolder('documentServiceFolder')">Document Service</li>
      <li onclick="openSubFolder('businessSubFolder')">Business</li>
    </ul>
    <button class="back-button" onclick="showDashboard()">Back to Dashboard</button>
  </div>

  <!-- Investment Subfolders -->
  <div id="goldFolder" class="container" style="display:none;">
    <h3>Gold Investment Contact</h3>
    <form onsubmit="handleSubmit(event, 'Gold Investment')">
      <label>Name:</label><input type="text" name="name" required/>
      <label>Email:</label><input type="email" name="email" required/>
      <label>Phone:</label><input type="tel" name="phone" required/>
      <label>Message:</label><textarea name="message" rows="4" required></textarea>
      <button type="submit" class="submit-btn">Submit via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToMainSection()">Back to Investment</button>
  </div>

  <div id="silverFolder" class="container" style="display:none;">
    <h3>Silver Investment Contact</h3>
    <form onsubmit="handleSubmit(event, 'Silver Investment')">
      <label>Name:</label><input type="text" name="name" required/>
      <label>Email:</label><input type="email" name="email" required/>
      <label>Phone:</label><input type="tel" name="phone" required/>
      <label>Message:</label><textarea name="message" rows="4" required></textarea>
      <button type="submit" class="submit-btn">Submit via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToMainSection()">Back to Investment</button>
  </div>

  <div id="realEstateFolder" class="container" style="display:none;">
    <h3>Real Estate Investment Contact</h3>
    <form onsubmit="handleSubmit(event, 'Real Estate Investment')">
      <label>Name:</label><input type="text" name="name" required/>
      <label>Email:</label><input type="email" name="email" required/>
      <label>Phone:</label><input type="tel" name="phone" required/>
      <label>Message:</label><textarea name="message" rows="4" required></textarea>
      <button type="submit" class="submit-btn">Submit via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToMainSection()">Back to Investment</button>
  </div>

  <div id="businessFolder" class="container" style="display:none;">
    <h3>Investment Business Contact</h3>
    <form onsubmit="handleSubmit(event, 'Investment Business')">
      <label>Name:</label><input type="text" name="name" required/>
      <label>Email:</label><input type="email" name="email" required/>
      <label>Phone:</label><input type="tel" name="phone" required/>
      <label>Message:</label><textarea name="message" rows="4" required></textarea>
      <button type="submit" class="submit-btn">Submit via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToMainSection()">Back to Investment</button>
  </div>

  <div id="othersFolder" class="container" style="display:none;">
    <h3>Other Investments Contact</h3>
    <form onsubmit="handleSubmit(event, 'Other Investments')">
      <label>Name:</label><input type="text" name="name" required/>
      <label>Email:</label><input type="email" name="email" required/>
      <label>Phone:</label><input type="tel" name="phone" required/>
      <label>Message:</label><textarea name="message" rows="4" required></textarea>
      <button type="submit" class="submit-btn">Submit via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToMainSection()">Back to Investment</button>
  </div>

  <!-- Business Subfolders -->
  <div id="documentServiceFolder" class="container" style="display:none;">
    <h3>Document Service Contact</h3>
    <form onsubmit="handleSubmit(event, 'Document Service')">
      <label>Name:</label><input type="text" name="name" required/>
      <label>Email:</label><input type="email" name="email" required/>
      <label>Phone:</label><input type="tel" name="phone" required/>
      <label>Message:</label><textarea name="message" rows="4" required></textarea>
      <button type="submit" class="submit-btn">Submit via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToMainSection()">Back to Business</button>
  </div>

  <div id="businessSubFolder" class="container" style="display:none;">
    <h3>Business Contact</h3>
    <form onsubmit="handleSubmit(event, 'Business')">
      <label>Name:</label><input type="text" name="name" required/>
      <label>Email:</label><input type="email" name="email" required/>
      <label>Phone:</label><input type="tel" name="phone" required/>
      <label>Message:</label><textarea name="message" rows="4" required></textarea>
      <button type="submit" class="submit-btn">Submit via WhatsApp</button>
    </form>
    <button class="back-button" onclick="backToMainSection()">Back to Business</button>
  </div>
</body>
</html>
