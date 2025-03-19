Welcome to the TEAM-CONDE-ASSOCIATION wiki!
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Junte-se à melhor academia de Jiu-Jitsu e torne-se um campeão!">
    <title>Jiu-Jitsu Academy</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        body {
            background-color: #111;
            color: white;
            text-align: center;
        }
        header {
            background: rgba(0, 0, 0, 0.8);
            padding: 20px;
            font-size: 26px;
            font-weight: bold;
            position: fixed;
            width: 100%;
            top: 0;
            left: 0;
            z-index: 1000;
        }
        .hero {
            background: url('https://source.unsplash.com/1600x900/?jiu-jitsu') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-shadow: 2px 2px 10px black;
        }
        .hero h1 {
            font-size: 48px;
            margin-bottom: 10px;
        }
        .hero p {
            font-size: 20px;
            max-width: 600px;
            margin: auto;
        }
        .btn {
            background: red;
            color: white;
            padding: 12px 24px;
            font-size: 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 20px;
            transition: background 0.3s;
        }
        .btn:hover {
            background: darkred;
        }
        .content {
            padding: 60px 20px;
            max-width: 900px;
            margin: auto;
        }
        .form-container {
            background: #222;
            padding: 30px;
            border-radius: 10px;
            margin-top: 30px;
        }
        input {
            width: 100%;
            padding: 10px;
            margin-top: 10px;
            border: none;
            border-radius: 5px;
        }
    </style>
</head>
<body>
    <header>Jiu-Jitsu Academy</header>
    <div class="hero">
        <h1>DOMINE O JIU-JITSU</h1>
        <p>Torne-se mais forte, disciplinado e aprenda com os melhores instrutores.</p>
        <button class="btn" onclick="document.getElementById('inscricao').scrollIntoView({behavior: 'smooth'})">Inscreva-se Agora</button>
    </div>
    <div class="content">
        <h2>Por que Treinar Conosco?</h2>
        <p>Aprenda técnicas eficazes, ganhe confiança e alcance um novo nível no Jiu-Jitsu.</p>
        <div class="form-container" id="inscricao">
            <h3>Inscreva-se Agora</h3>
            <form id="inscricaoForm">
                <input type="text" id="nome" placeholder="Seu Nome" required>
                <input type="email" id="email" placeholder="Seu Email" required>
                <button class="btn" type="submit">Enviar Inscrição</button>
            </form>
        </div>
    </div>
    <script>
        document.getElementById('inscricaoForm').addEventListener('submit', function(event) {
            event.preventDefault();
            let nome = document.getElementById('nome').value;
            let email = document.getElementById('email').value;
            alert(`Obrigado, ${nome}! Sua inscrição foi enviada com sucesso.`);
            document.getElementById('inscricaoForm').reset();
        });
    </script>
</body>
</html>
