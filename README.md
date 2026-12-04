<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>QR Code - Confraternização METAFIO</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      margin: 0;
      background-color: #f4f4f9;
    }
    .card {
      background: white;
      padding: 30px;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      text-align: center;
    }
    img {
      margin: 20px 0;
    }
  </style>
</head>
<body>
  <div class="card">
    <h2>Moldura de Fotos METAFIO</h2>
    <!-- Gera o QR Code em alta resolução (300x300) -->
    <img 
      src="https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=https://nataliapereira55.github.io/-metafio-confraternizacao-/METAFIO_FOTOS.html" 
      alt="QR Code METAFIO" 
    />
    <p>Aponte a câmera do celular para acessar</p>
  </div>
</body>
</html>
