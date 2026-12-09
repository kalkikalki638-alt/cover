# Ex.06 Book Front Cover Page Design
## Date:08-12-2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kana - Book Cover</title>
<style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: #0f172a;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Georgia', serif;
  }
  .book {
    width: 340px;
    height: 520px;
    background: linear-gradient(160deg, #1e293b 0%, #0f172a 60%, #111827 100%);
    border-radius: 4px 16px 16px 4px;
    border-left: 12px solid #facc15;
    box-shadow: 0 30px 60px rgba(0,0,0,0.6), 20px 0 40px rgba(0,0,0,0.3);
    padding: 40px 30px;
    color: white;
    position: relative;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }
  .top { font-size: 11px; letter-spacing: 4px; color: #facc15; text-transform: uppercase; }
  h1 {
    font-size: 72px;
    line-height: 1;
    color: #facc15;
    text-shadow: 0 4px 20px rgba(250,204,21,0.4);
  }
  h1 span { display: block; font-size: 22px; letter-spacing: 6px; color: white; margin-top: 10px; }
  .line { width: 60px; height: 2px; background: #facc15; margin: 20px auto; }
  .desc { font-size: 14px; line-height: 1.6; color: #cbd5e1; font-style: italic; }
  .author { margin-top: 20px; }
  .author b { font-size: 18px; letter-spacing: 2px; }
  .author p { font-size: 12px; color: #94a3b8; margin-top: 4px; }
  .bottom {
    border-top: 1px solid rgba(255,255,255,0.2);
    padding-top: 15px;
    font-size: 11px;
    letter-spacing: 2px;
    color: #94a3b8;
    display: flex;
    justify-content: space-between;
  }
  .btn {
    position: absolute;
    bottom: -60px; left: 50%;
    transform: translateX(-50%);
    background: #facc15;
    color: #0f172a;
    border: none;
    padding: 12px 24px;
    border-radius: 30px;
    font-weight: bold;
    cursor: pointer;
  }
</style>
</head>
<body>

  <div class="book">
    <div class="top">Savetha Engineering College • Presents</div>

    <div>
      <h1>KANA<span>BOOK COVER</span></h1>
      <div class="line"></div>
      <p class="desc">"Oru chinna kathai, periya kanavu.<br>Ennoda public speaking journey."</p>
    </div>

    <div class="author">
      <b>K. KALKI</b>
      <p>B.E CSE - 1st Year • Reg No: 26018960</p>
    </div>

    <div class="bottom">
      <span>TAMIL NADU, INDIA</span>
      <span>2026</span>
    </div>

    <button class="btn" onclick="alert('Vanakkam Kalki! Book Open Aaguthu 📖')">Read Now →</button>
  </div>

</body>
</html>
```
## OUPUT:
![alt text](<Screenshot 2026-12-08 211349.png>)


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
