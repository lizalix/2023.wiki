<!DOCTYPE html>
<html>
<head>

  <title>Anuario 2023 LCM</title>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roxborough+CF&display=swap">   
    
   <style>
    body {
      font-family: 'didot', sans-serif;
      font-style: italic;
      margin: 20px;
      background-color: #CAB891;
      color: #70683B;
    }

    h1 {
      font-family: 'Roxborough CF', sans-serif;
      font-size: 36px;
      text-align: center;
      color: #81231E;
    }

    .logo {
      text-align: center;
    }

    .student-container {
      display: flex;
      justify-content: space-around;
      flex-wrap: wrap;
    }

    .student-card {
      width: 200px;
      border: 1px solid #5F6A54;
      border-radius: 8px;
      padding: 20px;
      margin: 20px;
      background-color: #FFFFFF;
      cursor: pointer;
    }

    .student-card img {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      display: block;
      margin: 0 auto 10px;
    }

    .student-card h2 {
      text-align: center;
    }

    .student-card p {
      text-align: center;
    }
  </style>
    
<meta property="og:title" content="Anuario 2023 LCM">
<meta property="og:description" content="Conoce a los estudiantes del Anuario 2023 de LCM.">
    
<meta property= "og:image" content="C:\Users\kathe\Downloads\logo.jpg">
</head>
<body>
  <h1>Anuario 2023 LCM</h1>
  
  <div class="logo">
    <img src="C:\Users\kathe\Downloads\logo.jpg" alt="Logo del colegio">
  </div>

  <div class="student-container">
    <div class="student-card" onclick="showStudent('Alison')">
      <img src="C:\Users\kathe\Downloads\WhatsApp Image 2023-07-25 at 21.32.41.jpeg" alt="Alison Estefanía Álvarez Samayoa">
      <h2>Alison Estefanía Álvarez Samayoa</h2>
      <p>Estudiante de 4.º bachillerato en ciencias y letras con orientación en diseño gráfico.</p>
    </div>

    <div class="student-card" onclick="showStudent('leidy')">
      <img src="C:\Users\kathe\Downloads\WhatsApp Image 2023-07-24 at 22.13.50.jpeg" alt="Leidy Alejandra Gónzales Ramos">
      <h2>Leidy Alejandra Gónzales Ramos</h2>
      <p>Estudiante de 4.º bachillerato en ciencias y letras con orientación en diseño gráfico.</p>
    </div>

    <div class="student-card" onclick="showStudent('katherine1')">
      <img src="C:\Users\kathe\Downloads\WhatsApp Image 2023-07-24 at 20.18.38.jpeg" alt="Katherine Michelle Figueroa Vásquez">
      <h2>Katherine Michelle Figueroa Vásquez</h2>
      <p>Estudiante de 4.º bachillerato en ciencias y letras con orientación en diseño gráfico. </p>
    </div>

    <div class="student-card" onclick="showStudent('katherine2')">
      <img src="C:\Users\kathe\Downloads\WhatsApp Image 2023-07-24 at 22.03.54.jpeg" alt="Katherine Meliza Escobar Teque">
      <h2>Katherine Meliza Escobar Teque</h2>
      <p>Estudiante de 4.º bachillerato en ciencias y letras con orientación en diseño gráfico. </p>
    </div>
  </div>

  <script>
    function showStudent(studentName) {
      window.location.href = studentName+ '.html';
    }
    </script>
     
</body>
</html>

