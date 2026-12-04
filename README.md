<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Currículo | Bianca Leticia Eyng</title>
  <style>
    :root {
      --ink: #202b36;
      --muted: #5e6b78;
      --accent: #245b73;
      --line: #d9e0e5;
      --paper: #ffffff;
      --soft: #f3f6f8;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 32px 16px;
      background: #e9eef1;
      color: var(--ink);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.45;
    }
    .resume {
      max-width: 900px;
      margin: 0 auto;
      background: var(--paper);
      box-shadow: 0 8px 30px rgba(20, 40, 55, .12);
    }
    header {
      padding: 38px 46px 30px;
      background: var(--ink);
      color: white;
    }
    h1 {
      margin: 0 0 8px;
      font-size: 34px;
      line-height: 1.08;
      letter-spacing: .4px;
      font-weight: 700;
    }
    .headline {
      margin: 0 0 18px;
      color: #c9dbe4;
      font-size: 15px;
      font-weight: 600;
      letter-spacing: 1.3px;
      text-transform: uppercase;
    }
    .contact {
      display: flex;
      flex-wrap: wrap;
      gap: 8px 22px;
      color: #eef3f6;
      font-size: 13px;
    }
    .contact a { color: inherit; text-decoration: none; }
    main {
      display: grid;
      grid-template-columns: 1fr 1.45fr;
      gap: 34px;
      padding: 34px 46px 42px;
    }
    section { margin: 0 0 26px; }
    h2 {
      margin: 0 0 13px;
      padding-bottom: 7px;
      border-bottom: 2px solid var(--accent);
      color: var(--accent);
      font-size: 15px;
      letter-spacing: 1.1px;
      text-transform: uppercase;
    }
    h3 {
      margin: 0 0 3px;
      font-size: 14px;
      line-height: 1.35;
    }
    p { margin: 3px 0; font-size: 13px; }
    .muted { color: var(--muted); }
    .item { margin-bottom: 15px; }
    .date { color: var(--muted); font-size: 12px; }
    ul {
      margin: 6px 0 0;
      padding-left: 18px;
    }
    li { margin: 0 0 6px; font-size: 13px; }
    .course { margin-bottom: 11px; }
    .course strong { display: block; font-size: 13px; }
    .course span { display: block; color: var(--muted); font-size: 12px; }
    .summary { font-size: 13.5px; }
    @media (max-width: 680px) {
      body { padding: 0; background: white; }
      .resume { box-shadow: none; }
      header { padding: 30px 24px 24px; }
      h1 { font-size: 29px; }
      main { grid-template-columns: 1fr; gap: 0; padding: 28px 24px; }
    }
    @media print {
      @page { size: A4; margin: 12mm; }
      body { padding: 0; background: white; }
      .resume { max-width: none; box-shadow: none; }
      header { padding: 25px 30px 20px; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
      main { padding: 24px 30px 20px; gap: 26px; }
      section { margin-bottom: 19px; break-inside: avoid; }
      .item, .course { break-inside: avoid; }
      a { color: inherit; }
    }
  </style>
</head>
<body>
  <article class="resume">
    <header>
      <h1>Bianca Leticia Eyng</h1>
      <p class="headline">Estudante do ensino médio técnico | Jovem aprendiz</p>
      <div class="contact">
        <span>Rua Irma Gustmann, 273 — Vila Germer, Timbó</span>
        <span><a href="tel:+5547933806239">(47) 93380-6239</a></span>
        <span><a href="mailto:biancaleticiaeyng5@gmail.com">biancaleticiaeyng5@gmail.com</a></span>
      </div>
    </header>

    <main>
      <aside>
        <section>
          <h2>Formação acadêmica</h2>
          <div class="item">
            <h3>Ensino Médio Técnico — Administração</h3>
            <p class="muted">CEDUP Timbó</p>
            <p class="date">2025 – 2027 · Em andamento</p>
          </div>
          <div class="item">
            <h3>Ensino Fundamental completo</h3>
            <p class="muted">Escola Municipal Maurício Germer</p>
            <p class="date">2016 – 2024</p>
          </div>
        </section>

        <section>
          <h2>Cursos e qualificações</h2>
          <div class="course">
            <strong>Aprendizagem Industrial de Auxiliar em Instalações Elétricas, Automação e Processos de Apoio Industrial</strong>
            <span>SENAI – Timbó · 2026</span>
          </div>
          <div class="course">
            <strong>Aprendizagem Industrial em Programador de Sistemas da Informação</strong>
            <span>Metisa Metalúrgica Timboense S/A · 2024</span>
          </div>
          <div class="course">
            <strong>Contabilidade Geral Completa</strong>
            <span>TecConcursos · 32h49 · Concluído em 16/08/2025</span>
          </div>
          <div class="course">
            <strong>Tecnologias da Indústria 4.0 na Automação</strong>
            <span>SENAI – Timbó · 4 horas</span>
          </div>
          <div class="course">
            <strong>Comunicação Profissional</strong>
            <span>SENAI – Timbó · 4 horas</span>
          </div>
          <div class="course">
            <strong>Cibersegurança Aplicada ao Uso de Ferramenta</strong>
            <span>SENAI – Timbó · 4 horas</span>
          </div>
          <div class="course">
            <strong>Tecnologias 4.0 no Contexto da Indústria</strong>
            <span>SENAI – Timbó · 40 horas</span>
          </div>
          <div class="course">
            <strong>Cultura Lean</strong>
            <span>SENAI – Timbó · 30 horas</span>
          </div>
          <div class="course">
            <strong>Ferramentas Digitais de Gestão</strong>
            <span>SENAI – Timbó · 20 horas</span>
          </div>
          <div class="course">
            <strong>Gestão de Projetos</strong>
            <span>SENAI – Timbó · 30 horas</span>
          </div>
          <div class="course">
            <strong>Gestão do Tempo e Produtividade</strong>
            <span>SENAI – Timbó · 20 horas</span>
          </div>
          <div class="course">
            <strong>Introdução à Internet das Coisas</strong>
            <span>SENAI – Timbó · 40 horas</span>
          </div>
          <div class="course">
            <strong>Design Thinking</strong>
            <span>SENAI – Timbó · 20 horas</span>
          </div>
          <div class="course">
            <strong>Scrum</strong>
            <span>SENAI – Timbó · 30 horas</span>
          </div>
          <div class="course">
            <strong>Ferramentas Google</strong>
            <span>SENAI – Timbó · 15/05/2024 a 04/06/2024</span>
          </div>
          <div class="course">
            <strong>Informática Aplicada</strong>
            <span>SENAI – Timbó · 19/04/2022 a 05/12/2022</span>
          </div>
        </section>
      </aside>

      <div>
        <section>
          <h2>Resumo profissional</h2>
          <p class="summary">
            Estudante do ensino médio técnico no CEDUP Timbó, cursando Administração,
            com formação complementar em programação de sistemas, instalações elétricas
            e automação. Participou de projetos relacionados ao desenvolvimento, à produção
            e à comercialização de produtos. Busca oportunidades para ampliar conhecimentos
            e contribuir com responsabilidade em atividades profissionais.
          </p>
        </section>

        <section>
          <h2>Experiência profissional</h2>
          <div class="item">
            <h3>Aprendiz de Auxiliar em Instalações Elétricas, Automação e Processos de Apoio Industrial</h3>
            <p class="muted">Metisa Metalúrgica Timboense S/A</p>
            <p class="date">22/01/2026 – 11/12/2026</p>
            <p>Realização de curso de aprendizagem na área de instalações elétricas, automação e processos de apoio industrial.</p>
          </div>
          <div class="item">
            <h3>Aprendiz de Auxiliar em Programador de Sistemas</h3>
            <p class="muted">Metisa Metalúrgica Timboense S/A</p>
            <p class="date">24/01/2024 – 06/12/2024</p>
            <p>Realização de curso de Programação de Sistemas.</p>
          </div>
        </section>

        <section>
          <h2>Projetos e participações</h2>
          <ul>
            <li>Participação em projetos relacionados ao desenvolvimento, à produção e à comercialização de produtos.</li>
            <li>Líder de turma — SENAI Timbó (2026).</li>
            <li>Participação no Grêmio Estudantil da Escola Municipal Maurício Germer (março/2023 a dezembro/2024).</li>
          </ul>
        </section>

        <section>
          <h2>Conquistas e reconhecimentos</h2>
          <ul>
            <li>Uma medalha e três menções honrosas na OBMEP, entre 2022 e 2024.</li>
            <li>3º lugar em campeonato de xadrez.</li>
            <li>1º lugar em diversas competições esportivas entre escolas da Fundação Municipal de Esportes.</li>
          </ul>
        </section>
      </div>
    </main>
  </article>
</body>
</html>
