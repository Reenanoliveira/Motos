<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Site de Motos Acessível</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      background-color: #f4f4f4;
      color: #333;
      margin: 0;
      padding: 0;
    }
    header, nav, main, footer {
      max-width: 900px;
      margin: auto;
      padding: 1rem;
    }
    header {
      background-color: #222;
      color: #fff;
      text-align: center;
      padding: 2rem 1rem;
    }
    nav {
      background-color: #444;
      padding: 0.5rem;
      margin-bottom: 1rem;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      margin-right: 1rem;
      font-weight: bold;
    }
    nav a:focus, nav a:hover {
      text-decoration: underline;
      outline: 2px solid #fff;
    }
    img {
      max-width: 100%;
      height: auto;
    }
    h1, h2 {
      margin-top: 0;
    }
    .moto-info {
      background-color: #fff;
      padding: 1rem;
      border-radius: 5px;
      box-shadow: 0 0 5px rgba(0,0,0,0.1);
    }
    footer {
      text-align: center;
      font-size: 0.9rem;
      color: #666;
      margin-top: 2rem;
      padding: 1rem 0;
    }
  </style>
</head>
<body>
  <header>
    <h1>Paixão por Motos</h1>
    <p>O melhor site para amantes de motocicletas</p>
  </header>

  <nav aria-label="Menu principal">
    <a href="#modelos" accesskey="1">Modelos</a>
    <a href="#dicas" accesskey="2">Dicas</a>
    <a href="#contato" accesskey="3">Contato</a>
  </nav>

  <main>
    <section id="modelos" class="moto-info" tabindex="0" aria-labelledby="modelos-title">
      <h2 id="modelos-title">Modelos Populares de Motos</h2>
      <article>
        <h3>Honda CG 160</h3>
        <img src="https://upload.wikimedia.org/wikipedia/commons/3/3a/Honda_CG_160_Start_2019.jpg" alt="Moto Honda CG 160 vermelha" />
        <p>A Honda CG 160 é uma moto popular, econômica e ideal para o uso diário.</p>
      </article>
      <article>
        <h3>Yamaha MT-07</h3>
        <img src="https://upload.wikimedia.org/wikipedia/commons/7/7a/Yamaha_MT-07_2018.jpg" alt="Moto Yamaha MT-07 azul" />
        <p>A Yamaha MT-07 é uma moto naked com ótimo desempenho e design moderno.</p>
      </article>
    </section>

    <section id="dicas" tabindex="0" aria-labelledby="dicas-title">
      <h2 id="dicas-title">Dicas para Motociclistas</h2>
      <ul>
        <li>Use sempre capacete e equipamentos de proteção.</li>
        <li>Mantenha a manutenção da moto em dia.</li>
        <li>Respeite as leis de trânsito e sinalização.</li>
        <li>Esteja atento às condições da pista e do clima.</li>
      </ul>
    </section>

    <section id="contato" tabindex="0" aria-labelledby="contato-title">
      <h2 id="contato-title">Contato</h2>
      <form action="#" method="post" aria-label="Formulário de contato">
        <div>
          <label for="nome">Nome:</label><br />
          <input type="text" id="nome" name="nome" required aria-required="true" />
        </div>
        <div>
          <label for="email">E-mail:</label><br />
          <input type="email" id="email" name="email" required aria-required="true" />
        </div>
        <div>
          <label for="mensagem">Mensagem:</label><br />
          <textarea id="mensagem" name="mensagem" rows="4" required aria-required="true"></textarea>
        </div>
        <button type="submit">Enviar</button>
      </form>
    </section>
  </main>

  <footer>
    <p>©️ 2024 Paixão por Motos. Todos os direitos reservados.</p>
  </footer>
</body>
</html>
