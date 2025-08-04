<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Enigmas & Códigos</title>
  <style>
    body {
      font-family: 'Arial', sans-serif;
      background-color: #111;
      color: #eee;
      text-align: center;
      padding: 40px;
    }
    input, button {
      padding: 10px;
      font-size: 16px;
    }
    .enigma {
      margin-top: 30px;
      border: 1px solid #444;
      padding: 20px;
      border-radius: 8px;
      background-color: #222;
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
    }
  </style>
</head>
<body>

  <h1>Bem-vindo ao Mundo dos Enigmas</h1>
  <p>Você consegue resolver este?</p>

  <div class="enigma">
    <h2>Enigma 1:</h2>
    <p>"Tenho cidades, mas não casas; rios, mas não água; florestas, mas não árvores. O que sou eu?"</p>
    
    <input type="text" id="resposta" placeholder="Digite sua resposta...">
    <button onclick="verificarResposta()">Enviar</button>

    <p id="feedback"></p>
  </div>

  <script>
    function verificarResposta() {
      const resposta = document.getElementById('resposta').value.toLowerCase().trim();
      const feedback = document.getElementById('feedback');
      
      if (resposta === 'mapa') {
        feedback.innerHTML = "✅ Correto! Você acertou o enigma!";
        feedback.style.color = 'lightgreen';
      } else {
        feedback.innerHTML = "❌ Resposta incorreta. Tente novamente!";
        feedback.style.color = 'red';
      }
    }
  </script>

</body>
</html>
