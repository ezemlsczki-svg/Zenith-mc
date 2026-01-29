<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ZENITH | REGRAS OFICIAIS</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --neon-blue: #00f2ff;
            --warning-red: #ff0055;
            --xray-green: #00ff88;
            --bg-dark: #050508;
        }

        body {
            margin: 0;
            padding: 0;
            background: var(--bg-dark);
            color: #fff;
            font-family: 'Rajdhani', sans-serif;
            background-image: radial-gradient(circle at top, #0a1a2f 0%, #050508 100%);
        }

        header {
            text-align: center;
            padding: 40px 20px;
            background: linear-gradient(to bottom, rgba(0, 242, 255, 0.15), transparent);
        }

        .header-img {
            width: 100%;
            max-width: 280px;
            height: auto;
            margin-bottom: 15px;
            filter: drop-shadow(0 0 15px var(--neon-blue));
            border-radius: 15px;
            border: 1px solid var(--neon-blue);
        }

        .logo {
            font-family: 'Orbitron', sans-serif;
            font-size: 3.5rem;
            letter-spacing: 10px;
            text-shadow: 0 0 20px var(--neon-blue);
            margin: 0;
        }

        .container { padding: 20px; }

        /* ESTILO DO BOTÃO DE IP */
        .ip-card {
            background: rgba(0, 255, 136, 0.05);
            border: 2px solid var(--xray-green);
            border-radius: 15px;
            padding: 20px;
            margin: 20px 0;
            text-decoration: none;
            display: block;
            text-align: center;
            transition: 0.3s;
            box-shadow: 0 0 20px rgba(0, 255, 136, 0.2);
        }

        .ip-card:active { transform: scale(0.95); background: rgba(0, 255, 136, 0.15); }

        .ip-label { font-family: 'Orbitron', sans-serif; color: var(--xray-green); font-size: 1rem; display: block; }
        .ip-val { font-size: 1.8rem; font-weight: 900; display: block; margin: 5px 0; letter-spacing: 2px; }
        .port-val { opacity: 0.7; font-size: 1.1rem; }
        .click-hint { font-size: 0.8rem; color: var(--xray-green); display: block; margin-top: 10px; animation: blink 1.5s infinite; }

        @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }

        .section-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.8rem;
            color: var(--neon-blue);
            margin: 45px 0 25px 0;
            border-left: 5px solid var(--neon-blue);
            padding-left: 15px;
            display: block;
            background: rgba(0, 242, 255, 0.05);
        }

        .rule-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 20px;
        }

        .rule-num { color: var(--neon-blue); font-size: 2.2rem; font-weight: 900; display: block; margin-bottom: 5px; }
        .rule-title { font-size: 1.6rem; font-weight: 700; text-transform: uppercase; display: block; margin-bottom: 10px; }
        .rule-desc { font-size: 1.2rem; opacity: 0.9; color: #e0e0e0; line-height: 1.4; }

        .highlight-red { border: 2px solid var(--warning-red); box-shadow: 0 0 15px rgba(255, 0, 85, 0.2); }
        .highlight-red .rule-num, .highlight-red .rule-title { color: var(--warning-red); }

        .highlight-xray { border: 2px solid var(--xray-green); box-shadow: 0 0 20px rgba(0, 255, 136, 0.3); }
        .highlight-xray .rule-num, .highlight-xray .rule-title { color: var(--xray-green); }

        .discord-btn {
            display: block;
            background: #5865F2;
            color: white;
            text-decoration: none;
            text-align: center;
            padding: 25px;
            font-size: 1.5rem;
            font-weight: 900;
            border-radius: 15px;
            font-family: 'Orbitron', sans-serif;
            margin-bottom: 20px;
            box-shadow: 0 0 25px rgba(88, 101, 242, 0.5);
        }
    </style>
</head>
<body>

    <header>
        <img src="https://conservative-red-4lypqo9vkd.edgeone.app/Screenshot_20260129_111934_Discord.jpg" alt="Zenith Logo" class="header-img">
        <h1 class="logo">ZENITH</h1>
        <p style="letter-spacing: 3px; opacity: 0.8; font-weight: bold; color: var(--neon-blue);">ZNT - SEMI ANARQUIA</p>
    </header>

    <div class="container">
        
        <a href="minecraft://?addExternalServer=ZENITH|143.14.79.253:4521" class="ip-card">
            <span class="ip-label">CONECTAR AO SERVIDOR</span>
            <span class="ip-val">143.14.79.253</span>
            <span class="port-val">PORTA: 4521</span>
            <span class="click-hint">CLIQUE PARA JOGAR</span>
        </a>

        <a href="https://discord.gg/9wgvpFjfw" class="discord-btn">ABRIR DISCORD</a>

        <h2 class="section-title">TERMOS DO DISCORD</h2>
        <div class="rule-card"><span class="rule-num">1.</span><span class="rule-title">Respeito sempre</span><span class="rule-desc">Qualquer tipo de preconceito, como racismo, homofobia, xenofobia, etc., resultará em banimento imediato.</span></div>
        <div class="rule-card"><span class="rule-num">2.</span><span class="rule-title">Sem flood ou spam</span><span class="rule-desc">Evite poluir o chat com mensagens repetidas, desnecessárias ou exageradas.</span></div>
        <div class="rule-card"><span class="rule-num">3.</span><span class="rule-title">Divulgação proibida</span><span class="rule-desc">Não é permitido divulgar outros servidores, redes sociais ou convites.</span></div>
        <div class="rule-card"><span class="rule-num">4.</span><span class="rule-title">Conteúdo inadequado</span><span class="rule-desc">Proibido enviar imagens, vídeos ou gifs com gore, NSFW, +18 ou conteúdo chocante.</span></div>
        <div class="rule-card"><span class="rule-num">5.</span><span class="rule-title">Respeite a equipe</span><span class="rule-desc">Qualquer tipo de ofensa à staff pode resultar em mute ou ban.</span></div>

        <h2 class="section-title">TERMOS DO MINECRAFT</h2>
        <div class="rule-card"><span class="rule-num">1.</span><span class="rule-title">Sem hacks ou trapaças</span><span class="rule-desc">O uso de cheats no PvP ou movimentação é proibido.</span></div>
        <div class="rule-card"><span class="rule-num">2.</span><span class="rule-title">Nada de explorar bugs</span><span class="rule-desc">Duplicações ou glitches que gerem vantagem serão punidos.</span></div>
        <div class="rule-card"><span class="rule-num">3.</span><span class="rule-title">Proibida a divulgação</span><span class="rule-desc">Não divulgue servidores ou redes sociais dentro do jogo.</span></div>
        <div class="rule-card"><span class="rule-num">4.</span><span class="rule-title">Skins e capas adequadas</span><span class="rule-desc">Evite skins invisíveis, ofensivas ou +18.</span></div>
        <div class="rule-card"><span class="rule-num">5.</span><span class="rule-title">Privacidade</span><span class="rule-desc">É proibido vazar informações pessoais de qualquer membro.</span></div>
        <div class="rule-card"><span class="rule-num">6.</span><span class="rule-title">Venda com dinheiro real</span><span class="rule-desc">Comercialização de itens por dinheiro real é proibida.</span></div>
        <div class="rule-card"><span class="rule-num">7.</span><span class="rule-title">Reembolsos</span><span class="rule-desc">Apenas com provas concretas.</span></div>
        <div class="rule-card"><span class="rule-num">8.</span><span class="rule-title">Evite farms com lag</span><span class="rule-desc">Qualquer farm que prejudique o servidor será removida.</span></div>
        <div class="rule-card"><span class="rule-num">9.</span><span class="rule-title">Respeite os administradores</span><span class="rule-desc">Atitudes tóxicas contra a administração resultarão em punição.</span></div>
        <div class="rule-card highlight-red"><span class="rule-num">10.</span><span class="rule-title">Proibido duplicação</span><span class="rule-desc">Isso é extremamente errado. Quem duplicar será punido severamente.</span></div>
        <div class="rule-card highlight-xray"><span class="rule-num">11.</span><span class="rule-title">Xray totalmente permitido!</span><span class="rule-desc">Podem usar o xray tranquilo pois no servidor é totalmente permitido e legalizado.</span></div>

        <p style="text-align: center; font-size: 1rem; padding: 40px; opacity: 0.6; font-family: 'Orbitron';">Zenith - ZNT - Semi Anarquia</p>
    </div>
</body>
</html>
