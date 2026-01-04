<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interface Estilo Hacker</title>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        body {
            background-color: #0a0a0a;
            color: #ffffff;
            font-family: 'JetBrains Mono', monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }

        /* Gradiente de fundo sutil para profundidade */
        body::before {
            content: "";
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background: radial-gradient(circle, rgba(20,20,20,1) 0%, rgba(0,0,0,1) 100%);
            z-index: -1;
        }

        .stats {
            display: flex;
            gap: 50px;
            margin-bottom: 30px;
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: bold;
            display: block;
        }

        .stat-label {
            font-size: 0.8rem;
            color: #888;
            margin-top: 5px;
        }

        /* ASCII Art */
        .ascii-art {
            white-space: pre;
            font-size: 10px;
            line-height: 1.2;
            margin-bottom: 40px;
            text-align: center;
        }

        .description {
            color: #888;
            font-size: 0.9rem;
            margin-bottom: 40px;
        }

        /* Botões */
        .button-container {
            display: flex;
            gap: 20px;
        }

        .btn {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px 25px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            transition: transform 0.2s, opacity 0.2s;
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }

        .btn:hover {
            transform: translateY(-2px);
            opacity: 0.9;
        }

        .btn-discord {
            background-color: #ffffff;
            color: #000000;
        }

        .btn-recovery {
            background-color: #1a1a1a;
            color: #ffffff;
            border: 1px solid #333;
        }

        /* Rodapé Ativar Windows (Estético) */
        .windows-watermark {
            position: fixed;
            bottom: 20px;
            right: 20px;
            color: rgba(255, 255, 255, 0.3);
            text-align: right;
            font-size: 12px;
            pointer-events: none;
        }
    </style>
</head>
<body>

    <div class="stats">
        <div class="stat-item">
            <span class="stat-number">162488</span>
            <span class="stat-label">Total Users</span>
        </div>
        <div class="stat-item">
            <span class="stat-number">2M+</span>
            <span class="stat-label">Total Hits</span>
        </div>
    </div>

    <div class="ascii-art">
 /$$$$$$ /$$      /$$ /$$      /$$ /$$$$$$$ /$$$$$$$$ /$$$$$$$$ /$$$$$$  /$$
|_  $$_/| $$$    /$$$| $$$    /$$$| $$__  $$| $$_____/|__  $$__/| $$__  $$| $$
  | $$  | $$$$  /$$$$| $$$$  /$$$$| $$  \ $$| $$         | $$   | $$  \ $$| $$
  | $$  | $$ $$/$$ $$| $$ $$/$$ $$| $$$$$$$/| $$$$$      | $$   | $$$$$$$$| $$
  | $$  | $$  $$$| $$| $$  $$$| $$| $$__  $$| $$__/      | $$   | $$__  $$| $$
  | $$  | $$\  $ | $$| $$\  $ | $$| $$  \ $$| $$         | $$   | $$  | $$| $$
 /$$$$$$| $$ \/  | $$| $$ \/  | $$| $$  | $$| $$$$$$$$   | $$   | $$  | $$| $$$$$$$$
|______/|__/     |__/|__/     |__/|__/  |__/|________/   |__/   |__/  |__/|________/
    </div>

    <div class="description">
        At your service since 2021, soliciting over 2M logs
    </div>

    <div class="button-container">
        <a href="#" class="btn btn-discord">
            <i class="fab fa-discord"></i> Login with Discord
        </a>
        <a href="#" class="btn btn-recovery">
            <i class="fas fa-lock"></i> Login with Recovery
        </a>
    </div>

    <div class="windows-watermark">
        Ativar o Windows<br>
        Acesse Configurações para ativar o Windows.
    </div>

</body>
</html>
