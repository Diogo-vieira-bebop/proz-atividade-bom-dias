<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Troca de Cor</title>
    <style>
        body {
            transition: background-color 1s;
            color: black;
            text-align: center;
            padding: 70px;
            font-family: 'Times New Roman', Times, serif;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
            font-family: 'Times New Roman', Times, serif;
            background-color: #13130c;
            color: white;
            border: none;
            border-radius: 5px;
        }
            @media (max-width: 768px) {
            body{font-size: 35px; padding-top: 50px;}
            button{font-size: 14px; padding: 8px 16px;}
            }
        
        h1 {
           font-size: 50px;
           animation: descendoVai 2s ease-in-out;
        }
           @keyframes descendoVai {
               0% { transform: translateY(-100px); opacity: 0; }
               100% { transform: translateY(0); opacity: 1; }
            
           }
        
    </style> 
</head>
<body>
    <h1 id="titulo">Bem Vindo!</h1>
    <p>Clique no botão para mudar a cor da página de acordo com o horário atual.</p>
    <button onclick="trocar()">Mudar Cor</button>

    <script>
        function trocar() {
            const hora = new Date().getHours();
            let cor;
            let mensagem;

            if (hora >= 6 && hora < 12) {
                cor = "#FFFF00"; 
                mensagem = "Bom dia!";
            } else if (hora >= 12 && hora < 18) {
                cor = "#FFE87C";
                mensagem = "Boa tarde!";
            } else {
                cor = "#1C1C1C"; 
                mensagem = "Boa noite!";
            }
            if (hora >= 18 || hora < 6) {
            cor = "#1C1C1C";
            mensagem = "Boa noite!";
            document.body.style.color = "white";
            } else {
            document.body.style.color = "black";
            }


            document.body.style.backgroundColor = cor;
            document.getElementById("titulo").innerText = mensagem;
        }
    </script>
</body>
</html>
