Welcome to the expose wiki!
[vrtipo_.txt](https://github.com/user-attachments/files/34530487/vrtipo_.txt)
 <!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carregando...</title>
    <style>
        body {
            margin: 0;
            background-color: black;
            color: red;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
            text-align: center;
            padding: 20px;
        }
        h1 {
            font-size: 28px;
            font-weight: bold;
            text-shadow: 0 0 10px rgba(255, 0, 0, 0.7);
        }
        .normal {
            background-color: white;
            color: black;
            font-family: Arial, sans-serif;
        }
    </style>
</head>
<body>

    <h1 id="texto">⚠️ ALERTA: VÍRUS DETECTADO NO SISTEMA ⚠️</h1>

    <script>
        const textoElement = document.getElementById("texto");

        // Sequência de mensagens e tempos
        // 0 a 5 segundos: Mensagem de vírus
        // 5 a 10 segundos: Mensagem expondo o Nyamunda
        // 10 a 15 segundos: Mensagem de denúncia
        // Após 15 segundos: Volta ao normal

        setTimeout(() => {
            textoElement.textContent = "EU SEI QUE ÉS TU, EXPONDO NYAMUNDA!";
        }, 5000);

        setTimeout(() => {
            textoElement.textContent = "TE DENUNCIEI !";
        }, 10000);

        setTimeout(() => {
            // Volta ao funcionamento normal
            document.body.className = "normal";
            textoElement.style.textShadow = "none";
            textoElement.textContent = ".";
        }, 15000);
    </script>

</body>
</html>