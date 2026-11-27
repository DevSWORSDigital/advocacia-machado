This file is a merged representation of the entire codebase, combined into a single document by Repomix.

# File Summary

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Repository files (if enabled)
5. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- Some files may have been excluded based on .gitignore rules and Repomix's configuration
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files
- Files matching patterns in .gitignore are excluded
- Files matching default ignore patterns are excluded
- Files are sorted by Git change count (files with more changes are at the bottom)

# Directory Structure
```
background-image1.jpg
card-img.png
close.png
favicon.png
headset.png
IMG_6583.JPG
index.html
location.png
logo-prata - antiga.png
logo-prata.png
menu.png
mobile-style.css
phone.png
photorealistic-lawyer-environment.jpg
repomix.config.json
script.js
style.css
teste-card.png
whatsapp-float.css
whatsapp-float.js
whatsapp-float.png
whatsapp.png
```

# Files

## File: index.html
```html
<!doctype html>
<html lang="pt-BR" data-preview-mode="true">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, viewport-fit=cover"
    />
    <meta name="theme-color" content="#10191d" />
    <!-- MODO PORTFÓLIO: até a publicação oficial, não indexar este redesign. -->
    <meta name="robots" content="noindex, nofollow, noarchive" />
    <meta
      name="description"
      content="Henrique Machado, advogado criminalista em Maringá/PR. Informações sobre atuação em Direito Penal, trajetória profissional e canais de contato."
    />
    <title>Henrique Machado | Advocacia Criminal</title>
    <link rel="icon" href="favicon.png" type="image/png" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Manrope:wght@400;500;600;700;800&display=swap"
      rel="stylesheet"
    />
    <link rel="stylesheet" href="style.css" />
    <link rel="stylesheet" href="whatsapp-float.css" />
    <script src="script.js" defer></script>
    <script src="whatsapp-float.js" defer></script>
  </head>
  <body>
    <a class="skip-link" href="#conteudo">Pular para o conteúdo</a>

    <svg
      class="svg-sprite"
      xmlns="http://www.w3.org/2000/svg"
      aria-hidden="true"
      focusable="false"
    >
      <symbol id="icon-arrow" viewBox="0 0 24 24">
        <path d="M5 12h14m-6-6 6 6-6 6" />
      </symbol>
      <symbol id="icon-arrow-up" viewBox="0 0 24 24">
        <path d="M5 18 19 4M8 4h11v11" />
      </symbol>
      <symbol id="icon-pin" viewBox="0 0 24 24">
        <path d="M20 10c0 5-8 11-8 11S4 15 4 10a8 8 0 0 1 16 0Z" />
        <circle cx="12" cy="10" r="2.5" />
      </symbol>
      <symbol id="icon-phone" viewBox="0 0 24 24">
        <path
          d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3.1 19.7 19.7 0 0 1-6-6A19.8 19.8 0 0 1 2.1 4.2 2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7l.5 3a2 2 0 0 1-.6 1.8L7 10a16 16 0 0 0 7 7l1.5-2a2 2 0 0 1 1.8-.6l3 .5a2 2 0 0 1 1.7 2Z"
        />
      </symbol>
      <symbol id="icon-message" viewBox="0 0 24 24">
        <path
          d="M21 11.5a8.4 8.4 0 0 1-.9 3.8A8.5 8.5 0 0 1 12.5 20a8.4 8.4 0 0 1-3.8-.9L3 21l1.9-5.7a8.4 8.4 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.4 8.4 0 0 1 3.8-.9h.5a8.5 8.5 0 0 1 8 8v.5Z"
        />
      </symbol>
      <symbol id="icon-mail" viewBox="0 0 24 24">
        <rect x="3" y="5" width="18" height="14" rx="2" />
        <path d="m3 7 9 6 9-6" />
      </symbol>
      <symbol id="icon-clock" viewBox="0 0 24 24">
        <circle cx="12" cy="12" r="9" />
        <path d="M12 7v5l3 2" />
      </symbol>
      <symbol id="icon-chevron" viewBox="0 0 24 24">
        <path d="m6 9 6 6 6-6" />
      </symbol>
      <symbol id="icon-shield" viewBox="0 0 24 24">
        <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10Z" />
        <path d="m9 12 2 2 4-4" />
      </symbol>
    </svg>

    <div class="topline">
      <div class="container topline__inner">
        <span
          >ADVOCACIA CRIMINAL <span class="topline__dot"></span> MARINGÁ /
          PR</span
        >
        <span class="topline__aside">Atendimento presencial e virtual</span>
      </div>
    </div>

    <header class="site-header" id="topo">
      <div class="container header__inner">
        <a
          href="#inicio"
          class="brand"
          aria-label="Henrique Machado, voltar ao início"
        >
          <span class="brand__mark"
            ><img src="logo-prata.png" alt="" width="48" height="48" /> ></span
          >
          <span class="brand__text"
            ><strong>HENRIQUE MACHADO</strong
            ><small>ADVOCACIA CRIMINAL</small></span
          >
        </a>

        <nav class="site-nav" id="navegacao" aria-label="Navegação principal">
          <a href="#inicio" class="nav-link">Início</a>
          <a href="#atuacao" class="nav-link">Áreas de atuação</a>
          <a href="#profissional" class="nav-link">O profissional</a>
          <a href="#trajetoria" class="nav-link">Trajetória</a>
          <a href="#contato" class="nav-link">Contato</a>
          <a class="nav-mobile-cta" href="#contato"
            >Informações de contato
            <svg class="icon"><use href="#icon-arrow" /></svg
          ></a>
        </nav>

        <a class="header-contact" href="#contato"
          >Entrar em contato
          <svg class="icon"><use href="#icon-arrow-up" /></svg
        ></a>
        <button
          class="menu-toggle"
          type="button"
          aria-controls="navegacao"
          aria-expanded="false"
          aria-label="Abrir menu de navegação"
        >
          <span></span><span></span>
        </button>
      </div>
    </header>
    <div class="nav-overlay" aria-hidden="true"></div>

    <main id="conteudo">
      <section class="hero" id="inicio" aria-labelledby="titulo-principal">
        <div class="hero__texture" aria-hidden="true"></div>
        <div class="container hero__grid">
          <div class="hero__copy" data-reveal>
            <p class="eyebrow eyebrow--light">
              <span class="eyebrow__line"></span> HENRIQUE MACHADO
              <span class="eyebrow__separator">/</span> OAB/PR 63.160
            </p>
            <h1 id="titulo-principal">
              Direito Penal.<br /><em>Técnica e</em><br />responsabilidade.
            </h1>
            <p class="hero__description">
              Atuação em advocacia criminal, com atenção individual às
              circunstâncias de cada situação e respeito às garantias legais.
            </p>
            <div class="hero__actions">
              <a href="#atuacao" class="btn btn--gold"
                >Conheça a atuação
                <svg class="icon"><use href="#icon-arrow-up" /></svg
              ></a>
              <a href="#profissional" class="text-link text-link--light"
                >O profissional
                <svg class="icon"><use href="#icon-arrow" /></svg
              ></a>
            </div>
            <div class="hero__footnote">
              <span class="hero__footnote-mark"></span> Atendimento presencial
              em Maringá e atendimento virtual.
            </div>
          </div>

          <div class="hero__visual" data-reveal>
            <div class="portrait__pattern" aria-hidden="true"></div>
            <div class="portrait__frame">
              <img
                class="portrait__img"
                src="card-img.png"
                alt="Retrato profissional de Henrique Machado"
                width="540"
                height="680"
                fetchpriority="high"
              />
              <span class="portrait__fallback" aria-hidden="true">HM</span>
            </div>
            <div
              class="portrait__plate"
              aria-label="Identificação profissional"
            >
              <span class="portrait__plate-rule"></span>
              <div>
                <strong>Henrique Machado</strong
                ><span>Advogado criminalista · OAB/PR 63.160</span>
              </div>
            </div>
            <span class="portrait__vertical" aria-hidden="true"
              >ADVOCACIA &nbsp;·&nbsp; MARINGÁ</span
            >
          </div>
        </div>
        <div class="hero__scroll" aria-hidden="true">
          <span class="hero__scroll-line"></span><span>EXPLORAR</span>
        </div>
      </section>

      <section class="identity-strip" aria-label="Informações profissionais">
        <div class="container identity-strip__grid">
          <div>
            <span class="identity-strip__index">01 /</span>
            <div>
              <strong>Advocacia criminal</strong
              ><small>Área de atuação profissional</small>
            </div>
          </div>
          <div>
            <span class="identity-strip__index">02 /</span>
            <div>
              <strong>OAB/PR 63.160</strong
              ><small>Identificação profissional</small>
            </div>
          </div>
          <div>
            <span class="identity-strip__index">03 /</span>
            <div>
              <strong>Maringá, Paraná</strong
              ><small>Atendimento presencial e virtual</small>
            </div>
          </div>
        </div>
      </section>

      <section
        class="section practice-section"
        id="atuacao"
        aria-labelledby="atuacao-titulo"
      >
        <div class="container">
          <div class="section-heading section-heading--two-col" data-reveal>
            <div>
              <p class="eyebrow">
                <span class="eyebrow__line"></span> 01 / ÁREAS DE ATUAÇÃO
              </p>
              <h2 id="atuacao-titulo">
                Atuação jurídica<br /><em>em Direito Penal.</em>
              </h2>
            </div>
            <p class="section-heading__intro">
              Conheça as principais frentes de atuação. Cada situação exige
              análise das circunstâncias, documentos e possibilidades jurídicas
              aplicáveis.
            </p>
          </div>

          <div class="practice-grid">
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">01</span
                ><span class="practice-card__body"
                  ><strong>Prisões e medidas de liberdade</strong
                  ><small
                    >Flagrante, medidas cautelares e pedidos de liberdade</small
                  ></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Acompanhamento em prisões em flagrante, pedidos de liberdade
                  provisória, relaxamento de prisão e revogação de prisão
                  preventiva ou temporária, conforme o caso.
                </p>
              </div>
            </details>
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">02</span
                ><span class="practice-card__body"
                  ><strong>Inquéritos e investigação criminal</strong
                  ><small
                    >Acompanhamento de procedimentos investigativos</small
                  ></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Acompanhamento de inquéritos policiais e questões relacionadas
                  a boletins de ocorrência, com orientação jurídica adequada à
                  fase do procedimento.
                </p>
              </div>
            </details>
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">03</span
                ><span class="practice-card__body"
                  ><strong>Ações penais</strong
                  ><small>Defesa técnica e assistência à acusação</small></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Atuação em ações penais na defesa da pessoa acusada e, nas
                  hipóteses cabíveis, como assistente de acusação em favor da
                  vítima.
                </p>
              </div>
            </details>
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">04</span
                ><span class="practice-card__body"
                  ><strong>Tribunal do Júri</strong
                  ><small>Atuação em processos submetidos ao Júri</small></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Acompanhamento e defesa técnica nas etapas de processos de
                  competência do Tribunal do Júri.
                </p>
              </div>
            </details>
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">05</span
                ><span class="practice-card__body"
                  ><strong>Habeas corpus</strong
                  ><small
                    >Medida constitucional de proteção à liberdade</small
                  ></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Análise da possibilidade jurídica de impetração de habeas
                  corpus em situações que envolvam constrangimento ilegal à
                  liberdade de locomoção.
                </p>
              </div>
            </details>
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">06</span
                ><span class="practice-card__body"
                  ><strong>Recursos e revisão criminal</strong
                  ><small>Atuação recursal e exame de decisões</small></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Interposição de recursos nos tribunais, inclusive superiores
                  quando cabível, e análise dos requisitos para eventual revisão
                  criminal.
                </p>
              </div>
            </details>
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">07</span
                ><span class="practice-card__body"
                  ><strong>Execução penal</strong
                  ><small>Acompanhamento do cumprimento da pena</small></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Atuação na fase de execução penal, incluindo análise de
                  pedidos de progressão de regime e benefícios legalmente
                  previstos.
                </p>
              </div>
            </details>
            <details class="practice-card" data-reveal>
              <summary>
                <span class="practice-card__number">08</span
                ><span class="practice-card__body"
                  ><strong>Consultoria criminal</strong
                  ><small>Orientação em questões de Direito Penal</small></span
                ><span class="practice-card__plus" aria-hidden="true"></span>
              </summary>
              <div class="practice-card__detail">
                <p>
                  Consultoria e orientação jurídica sobre situações relacionadas
                  ao Direito Penal, com avaliação individualizada do contexto
                  apresentado.
                </p>
              </div>
            </details>
          </div>
          <p class="practice-note">
            <svg class="icon"><use href="#icon-shield" /></svg> A viabilidade de
            qualquer medida depende da análise jurídica do caso concreto. Não há
            promessa de resultados.
          </p>
        </div>
      </section>

      <section class="quote-band" aria-label="Princípio de atuação">
        <div class="container quote-band__inner" data-reveal>
          <!-- <span class="quote-band__star" aria-hidden="true">✳</span> -->
          <p>
            “O exercício da advocacia começa pela compreensão cuidadosa de cada
            situação.”
          </p>
          <span class="quote-band__caption"
            >COMPROMISSO COM UMA ATUAÇÃO RESPONSÁVEL</span
          >
        </div>
      </section>

      <section
        class="section profile-section"
        id="profissional"
        aria-labelledby="profissional-titulo"
      >
        <div class="container profile-grid">
          <div class="profile-art" data-reveal>
            <div
              class="profile-art__photo"
              role="img"
              aria-label="Ambiente profissional de escritório"
            ></div>
            <div class="profile-art__label">
              <span>HENRIQUE MACHADO</span><strong>Direito Penal</strong
              ><small>Maringá · Paraná</small>
            </div>
            <span class="profile-art__corner" aria-hidden="true"></span>
          </div>
          <div class="profile-content" data-reveal>
            <p class="eyebrow">
              <span class="eyebrow__line"></span> 02 / O PROFISSIONAL
            </p>
            <h2 id="profissional-titulo">
              Uma trajetória<br />dedicada à <em>advocacia criminal.</em>
            </h2>
            <p class="profile-content__lead">
              Henrique Machado atua como advogado criminalista desde 2011, com
              experiência na área penal iniciada em 2004, durante estágio na
              Primeira Vara Criminal de Maringá e no Tribunal do Júri.
            </p>
            <p>
              Sua trajetória inclui atuação em defesa criminal e assistência à
              acusação, além de formação continuada em Direito Penal e Processo
              Penal.
            </p>
            <p>
              O atendimento parte da escuta, da análise dos elementos
              disponíveis e da avaliação das medidas jurídicas pertinentes a
              cada situação.
            </p>
            <div class="profile-signature">
              <span class="profile-signature__monogram">HM</span>
              <div>
                <strong>Henrique Machado</strong
                ><small>Advogado · OAB/PR 63.160</small>
              </div>
            </div>
            <a href="#trajetoria" class="text-link"
              >Conheça a trajetória
              <svg class="icon"><use href="#icon-arrow" /></svg
            ></a>
          </div>
        </div>
      </section>

      <section
        class="section timeline-section"
        id="trajetoria"
        aria-labelledby="trajetoria-titulo"
      >
        <div class="container">
          <div class="section-heading" data-reveal>
            <p class="eyebrow eyebrow--light">
              <span class="eyebrow__line"></span> 03 / TRAJETÓRIA
            </p>
            <h2 id="trajetoria-titulo">Experiência e <em>formação.</em></h2>
            <p class="timeline-section__intro">
              Marcos profissionais e acadêmicos informados na apresentação
              original do advogado.
            </p>
          </div>
          <div class="timeline">
            <div class="timeline__item" data-reveal>
              <span class="timeline__year">2004</span>
              <div>
                <small>INÍCIO DA TRAJETÓRIA</small>
                <h3>Experiência na área criminal</h3>
                <p>
                  Início de estágio na Primeira Vara Criminal de Maringá e no
                  Tribunal do Júri.
                </p>
              </div>
              <span class="timeline__dot" aria-hidden="true"></span>
            </div>
            <div class="timeline__item" data-reveal>
              <span class="timeline__year">2011</span>
              <div>
                <small>ATUAÇÃO PROFISSIONAL</small>
                <h3>Advocacia criminal</h3>
                <p>
                  Início da atuação como advogado criminalista, segundo o
                  histórico profissional apresentado.
                </p>
              </div>
              <span class="timeline__dot" aria-hidden="true"></span>
            </div>
            <div class="timeline__item" data-reveal>
              <span class="timeline__year">2014</span>
              <div>
                <small>FORMAÇÃO ACADÊMICA</small>
                <h3>Pós-graduação em Ciências Penais</h3>
                <p>Universidade Estadual de Maringá (UEM).</p>
              </div>
              <span class="timeline__dot" aria-hidden="true"></span>
            </div>
            <div class="timeline__item" data-reveal>
              <span class="timeline__year">2023</span>
              <div>
                <small>FORMAÇÃO ACADÊMICA</small>
                <h3>Pós-graduação em Direito Penal e Processo Penal</h3>
                <p>Instituto de Direito Constitucional e Cidadania (IDCC).</p>
              </div>
              <span class="timeline__dot" aria-hidden="true"></span>
            </div>
          </div>
          <!-- <p class="timeline-disclaimer">
            Dados biográficos extraídos do material fornecido para o projeto de
            2024; confirmar atualização antes de publicar oficialmente.
          </p> -->
        </div>
      </section>

      <section
        class="section process-section"
        id="atendimento"
        aria-labelledby="atendimento-titulo"
      >
        <div class="container">
          <div class="section-heading section-heading--two-col" data-reveal>
            <div>
              <p class="eyebrow">
                <span class="eyebrow__line"></span> 04 / ATENDIMENTO
              </p>
              <h2 id="atendimento-titulo">
                Informação clara.<br /><em>Atendimento individual.</em>
              </h2>
            </div>
            <p class="section-heading__intro">
              Os canais de contato permitem solicitar informações sobre
              atendimento presencial ou virtual. A orientação profissional
              depende da análise das circunstâncias apresentadas.
            </p>
          </div>
          <div class="process-grid">
            <div class="process-card" data-reveal>
              <span class="process-card__num">01</span>
              <div class="process-card__line"></div>
              <h3>Primeiro contato</h3>
              <p>
                Utilize um dos canais informados para consultar a
                disponibilidade de atendimento.
              </p>
            </div>
            <div class="process-card" data-reveal>
              <span class="process-card__num">02</span>
              <div class="process-card__line"></div>
              <h3>Apresentação da situação</h3>
              <p>
                As informações relevantes são compreendidas em ambiente
                profissional, respeitando a confidencialidade.
              </p>
            </div>
            <div class="process-card" data-reveal>
              <span class="process-card__num">03</span>
              <div class="process-card__line"></div>
              <h3>Orientação jurídica</h3>
              <p>
                Possíveis encaminhamentos são avaliados à luz dos fatos e da
                legislação aplicável.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section
        class="section faq-section"
        id="duvidas"
        aria-labelledby="duvidas-titulo"
      >
        <div class="container faq-grid">
          <div class="faq-intro" data-reveal>
            <p class="eyebrow">
              <span class="eyebrow__line"></span> 05 / INFORMAÇÕES
            </p>
            <h2 id="duvidas-titulo">Dúvidas<br /><em>frequentes.</em></h2>
            <p>
              Informações gerais sobre atendimento. As respostas não substituem
              aconselhamento jurídico individualizado.
            </p>
            <a class="text-link" href="#contato"
              >Ver canais de contato
              <svg class="icon"><use href="#icon-arrow" /></svg
            ></a>
          </div>
          <div class="faq-list" data-reveal>
            <details class="faq-item">
              <summary>
                O atendimento pode ser realizado virtualmente?<span
                  class="faq-item__icon"
                  aria-hidden="true"
                ></span>
              </summary>
              <p>
                Sim. A apresentação profissional original informa atendimento
                presencial ou virtual. Modalidade e disponibilidade devem ser
                confirmadas diretamente com o advogado.
              </p>
            </details>
            <details class="faq-item">
              <summary>
                A atuação inclui defesa e assistência à acusação?<span
                  class="faq-item__icon"
                  aria-hidden="true"
                ></span>
              </summary>
              <p>
                Sim. O material original informa atuação tanto na defesa
                criminal quanto, quando juridicamente cabível, como assistente
                de acusação.
              </p>
            </details>
            <details class="faq-item">
              <summary>
                Como iniciar o contato com o profissional?<span
                  class="faq-item__icon"
                  aria-hidden="true"
                ></span>
              </summary>
              <p>
                Os canais informados são telefone, WhatsApp e e-mail.
                Recomenda-se informar apenas os dados iniciais necessários para
                solicitar atendimento, sem compartilhar documentos sensíveis por
                canais não confirmados.
              </p>
            </details>
            <details class="faq-item">
              <summary>
                Uma consulta garante determinado resultado?<span
                  class="faq-item__icon"
                  aria-hidden="true"
                ></span>
              </summary>
              <p>
                Não. A atuação profissional envolve análise técnica e orientação
                jurídica; nenhum resultado processual pode ser garantido
                antecipadamente.
              </p>
            </details>
          </div>
        </div>
      </section>

      <section
        class="contact-section"
        id="contato"
        aria-labelledby="contato-titulo"
      >
        <div class="container contact-grid">
          <div class="contact-copy" data-reveal>
            <p class="eyebrow eyebrow--light">
              <span class="eyebrow__line"></span> 06 / CONTATO
            </p>
            <h2 id="contato-titulo">
              Um canal aberto<br />para <em>informações.</em>
            </h2>
            <p>
              Entre em contato para verificar modalidades e disponibilidade de
              atendimento. Os dados abaixo são os informados na versão original
              do projeto e precisam ser confirmados antes de uso oficial.
            </p>
            <div class="contact-detail">
              <svg class="icon"><use href="#icon-pin" /></svg>
              <div>
                <strong>Endereço informado</strong
                ><span
                  >Rua Basílio Saltchuk, 762 · Sobreloja 05<br />Novo Centro ·
                  Maringá/PR</span
                >
              </div>
            </div>
            <div class="contact-detail">
              <svg class="icon"><use href="#icon-clock" /></svg>
              <div>
                <strong>Modalidades de atendimento</strong
                ><span>Presencial e virtual, mediante confirmação.</span>
              </div>
            </div>
          </div>
          <div class="contact-card" data-reveal>
            <span class="contact-card__eyebrow">CANAIS PROFISSIONAIS</span>
            <h3>Como prefere<br /><em>entrar em contato?</em></h3>
            <a
              data-contact="true"
              href="https://wa.me/5544991012343?text=Ol%C3%A1%2C%20Dr.%20Henrique.%20Gostaria%20de%20obter%20informa%C3%A7%C3%B5es%20sobre%20o%20atendimento."
              class="contact-card__link"
              target="_blank"
              rel="noopener noreferrer"
              ><span class="contact-card__link-icon"
                ><svg class="icon"><use href="#icon-message" /></svg></span
              ><span
                ><strong>WhatsApp</strong><small>(44) 99101-2343</small></span
              ><svg class="icon contact-card__arrow">
                <use href="#icon-arrow-up" /></svg
            ></a>
            <a
              data-contact="true"
              href="tel:+5544991012343"
              class="contact-card__link"
              ><span class="contact-card__link-icon"
                ><svg class="icon"><use href="#icon-phone" /></svg></span
              ><span
                ><strong>Telefone</strong><small>(44) 99101-2343</small></span
              ><svg class="icon contact-card__arrow">
                <use href="#icon-arrow-up" /></svg
            ></a>
            <a
              data-contact="true"
              href="mailto:advocaciamachado.mga@gmail.com"
              class="contact-card__link"
              ><span class="contact-card__link-icon"
                ><svg class="icon"><use href="#icon-mail" /></svg></span
              ><span
                ><strong>E-mail</strong
                ><small>advocaciamachado.mga@gmail.com</small></span
              ><svg class="icon contact-card__arrow">
                <use href="#icon-arrow-up" /></svg
            ></a>
            <p class="contact-card__note">
              O envio de mensagem não estabelece, por si só, relação
              profissional ou contratação.
            </p>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="container footer-top">
        <a
          href="#inicio"
          class="brand brand--footer"
          aria-label="Henrique Machado, voltar ao início"
          ><span class="brand__mark"
            ><img src="logo-prata.png" alt="" width="44" height="44" /> ></span
          ><span class="brand__text"
            ><strong>HENRIQUE MACHADO</strong
            ><small>ADVOCACIA CRIMINAL</small></span
          ></a
        >
        <p>Atuação profissional em Direito Penal.<br />Maringá · Paraná.</p>
        <div class="footer-links">
          <a href="#atuacao">Áreas de atuação</a
          ><a href="#profissional">O profissional</a
          ><a href="#trajetoria">Trajetória</a><a href="#contato">Contato</a>
        </div>
      </div>
      <div class="container footer-bottom">
        <span
          >© <span id="current-year">2026</span> Henrique Machado · OAB/PR
          63.160</span
        ><!-- <span
          >Informações de caráter institucional, sujeitas a atualização.</span
        > -->
      </div>
    </footer>

    <div class="mobile-contact">
      <a href="#contato"
        >Informações de contato
        <svg class="icon"><use href="#icon-arrow-up" /></svg
      ></a>
    </div>

    <!-- Contato direto, inclusive na prévia. Número já informado neste projeto. -->
    <aside
      class="whatsapp-float"
      aria-label="Contato para emergências criminais"
    >
      <a
        class="whatsapp-float__button"
        href="https://wa.me/5544991012343?text=Ol%C3%A1%2C%20Dr.%20Henrique.%20Preciso%20de%20atendimento%20para%20uma%20emerg%C3%AAncia%20criminal."
        target="_blank"
        rel="noopener noreferrer"
        aria-label="Falar com Henrique Machado pelo WhatsApp para uma emergência criminal (abre em nova aba)"
      >
        <svg
          class="whatsapp-float__icon"
          viewBox="0 0 32 32"
          aria-hidden="true"
          focusable="false"
        >
          <path
            class="whatsapp-float__outline"
            d="M16 3.5A12.4 12.4 0 0 0 5.3 22.2L3.6 28.5l6.5-1.7A12.4 12.4 0 1 0 16 3.5Z"
          />
          <path
            d="M12.2 9.5c-.3-.6-.6-.6-.9-.6h-.8c-.3 0-.7.1-1 .5-.4.4-1.3 1.3-1.3 3.1s1.3 3.5 1.5 3.8c.2.2 2.6 4.1 6.5 5.6 3.2 1.2 3.9 1 4.6.9.7-.1 2.2-.9 2.5-1.8.3-.9.3-1.7.2-1.8-.1-.2-.4-.3-.8-.5l-2.6-1.3c-.4-.1-.7-.2-1 .2-.3.5-1 1.3-1.2 1.5-.2.3-.5.3-.9.1-.4-.2-1.8-.7-3.3-2-1.2-1.1-2-2.4-2.2-2.8-.2-.4 0-.6.2-.8l.6-.7c.2-.2.3-.4.4-.7.2-.2.1-.5 0-.7l-1.2-2.7Z"
          />
        </svg>
      </a>

      <div
        class="whatsapp-float__message"
        id="whatsapp-emergency-message"
        aria-hidden="true"
        inert
      >
        <a
          class="whatsapp-float__copy"
          href="https://wa.me/5544991012343?text=Ol%C3%A1%2C%20Dr.%20Henrique.%20Preciso%20de%20atendimento%20para%20uma%20emerg%C3%AAncia%20criminal."
          target="_blank"
          rel="noopener noreferrer"
          aria-label="Emergência criminal: falar diretamente com Henrique Machado pelo WhatsApp (abre em nova aba)"
        >
          <span class="whatsapp-float__eyebrow">Emergência criminal?</span>
          <strong>Fale diretamente</strong>
          <span class="whatsapp-float__caption">
            pelo WhatsApp
            <svg class="icon" aria-hidden="true" focusable="false">
              <use href="#icon-arrow-up" />
            </svg>
          </span>
        </a>
        <button
          class="whatsapp-float__dismiss"
          type="button"
          aria-label="Ocultar mensagem de emergência"
        >
          <svg viewBox="0 0 24 24" aria-hidden="true" focusable="false">
            <path d="m7 7 10 10M17 7 7 17" />
          </svg>
        </button>
      </div>
    </aside>

    <div
      class="toast"
      id="preview-toast"
      role="status"
      aria-live="polite"
      aria-atomic="true"
    >
      <span
        >Esta é uma demonstração de portfólio. Os links da seção de contato
        estão desativados até a validação dos dados pelo profissional.</span
      ><button type="button" aria-label="Fechar aviso">×</button>
    </div>
  </body>
</html>
```

## File: mobile-style.css
```css
@media screen and (min-width: 0px) and (max-width: 480px) {
  html,
  body {
    overflow-x: hidden;
  }

  body {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  /* 🟢 ini: imagem background */

  .container-img {
    z-index: 0;
    position: absolute;
    background-image: url(./background-image1.jpg);
    overflow: hidden;
    background-repeat: no-repeat;
    background-size: cover;
    background-position: top center;
    width: 100%;
    opacity: 0.15;
  }

  /* 🔴 end: imagem background */

  /* ================== ini: header ================== */

  header {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    padding: 10px;
  }

  .social-icons {
    display: none;
  }

  .nav-list a {
    border-bottom: 0.5px solid rgba(128, 128, 128, 0.1);
    font-size: 18px;
    color: black;
  }

  .logo {
    text-align: center;
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
  }

  .mobile-menu {
    display: flex;
    width: 40px;
    filter: invert(100%) sepia(0%) saturate(100%) hue-rotate(0deg)
      brightness(100%) contrast(100%);
  }

  #container-closeMenu {
    display: flex;
    justify-content: end;
    padding: 20px;
    margin-top: 15px;
  }

  #close-menu {
    display: flex;
    justify-content: end;
    width: 20px;
  }

  .container-img,
  #inicio {
    height: 500px;
  }

  /* ================== 🟢 ini: Menu area ================== */

  .nav-list {
    display: flex;
    list-style: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border-radius: 0;
    background-color: rgb(241, 241, 241);
    flex-direction: column;
    transform: translateX(+100%);
    transition: transform 0.3s ease-in;
    z-index: 9999999999999999;
  }

  nav > a,
  .social-icons > a {
    color: white;
    text-decoration: none;
    padding: 10px;
  }

  .nav-list.active {
    transform: translateX(0px);
  }

  @keyframes navLinkFade {
    from {
      opacity: 0;
      transform: translateX(-50px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }

  .sticky-header {
    position: fixed;
    top: 0;
    width: 100%;
    height: 120px;
    z-index: 1000; /* Ajuste conforme necessário para garantir que o menu fique acima de outros elementos */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
    transition:
      background-color 0.3s ease-in-out,
      height 0.3s ease-in-out; /* Adicione uma transição suave para a mudança de cor, se desejar */
  }

  .sticky-header.sticky {
    height: 80px; /* Altura do header ao rolar a página */
    transition: height 0.5s ease-in-out;
  }

  .sticky {
    background-color: black; /* Adicione a cor de fundo desejada quando o menu estiver fixo */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
  }

  .logo-img {
    max-width: 150px; /* Tamanho inicial da largura da imagem do logo */
    max-height: 150px; /* Tamanho inicial da altura da imagem do logo */
    transition:
      max-width 0.3s ease-in-out,
      max-height 0.3s ease-in-out;
  }

  .logo-img.shrink {
    max-width: 100px; /* Tamanho desejado para a largura da imagem do logo ao rolar */
    max-height: 100px; /* Tamanho desejado para a altura da imagem do logo ao rolar */
  }

  /* ================== 🔴 end: Menu area =============== */
  /* ================== 🔴 end: header ================== */

  #buttom-1 {
    margin-top: 80px;
    z-index: 1;
    cursor: pointer;
    background-color: hsl(0, 60%, 50%);
    color: white;
    font-size: 16px;
    text-decoration: none;
    font-weight: 500;
    letter-spacing: 1px;
    padding: 10px 15px;
    border-radius: 10px;
    max-width: 300px;
    text-align: center;
    transition: 0.5s ease;
  }

  /* 🟢 ini: about us */

  .section-container {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 100%;
    padding: 0;
  }

  .professionalCard {
    overflow: hidden;
    display: flex;
    justify-content: center;
    margin: 0px 20px 20px 20px;
    border-radius: 10px;
    background: #e0e0e0;
    box-shadow:
      20px 20px 60px #bebebe,
      -20px -10px 40px #ffffff;
  }

  .container-info {
    width: 100%;
    position: relative;
    padding: 30px;
    overflow: hidden;
    border-radius: 15px;
  }

  .image-box {
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 7px;
    width: 100%;
    height: 300px;
    background-image: url(./card-img.png);
    background-position: top center;
    background-repeat: no-repeat;
    background-size: cover;
  }

  .nomeAdv {
    font-size: 22px;
    font-weight: 700;
    padding-top: 30px;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .registroOAB {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .especialidadeArea {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .atendimento {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 100%;
  }

  footer {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    background-color: black;
  }

  .footer-col {
    width: 100%;
    display: flex;
    flex-direction: column;
    justify-content: left;
    align-items: left;
    text-align: left;
  }

  /* 🔴 end: about us */
  /* 🟢 */
}

@media screen and (min-width: 481px) and (max-width: 768px) {
  html,
  body {
    overflow-x: hidden;
  }

  body {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  /* 🟢 ini: imagem background */

  .container-img {
    z-index: 0;
    position: absolute;
    background-image: url(./background-image1.jpg);
    overflow: hidden;
    background-repeat: no-repeat;
    background-size: cover;
    background-position: top center;
    width: 100%;
    opacity: 0.15;
  }

  /* 🔴 end: imagem background */

  /* ================== ini: header ================== */

  header {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    padding: 10px;
  }

  .social-icons {
    display: none;
  }

  .nav-list a {
    border-bottom: 0.5px solid rgba(128, 128, 128, 0.1);
    font-size: 18px;
    color: black;
  }

  .logo {
    text-align: center;
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
  }

  .mobile-menu {
    display: flex;
    width: 40px;
    filter: invert(100%) sepia(0%) saturate(100%) hue-rotate(0deg)
      brightness(100%) contrast(100%);
  }

  #container-closeMenu {
    display: flex;
    justify-content: end;
    padding: 20px;
    margin-top: 15px;
  }

  #close-menu {
    display: flex;
    justify-content: end;
    width: 20px;
  }

  .container-img,
  #inicio {
    height: 500px;
  }

  /* ================== 🟢 ini: Menu area ================== */

  .nav-list {
    display: flex;
    list-style: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border-radius: 0;
    background-color: rgb(241, 241, 241);
    flex-direction: column;
    transform: translateX(+100%);
    transition: transform 0.3s ease-in;
    z-index: 9999999999999999;
  }

  nav > a,
  .social-icons > a {
    color: white;
    text-decoration: none;
    padding: 10px;
  }

  .nav-list.active {
    transform: translateX(0px);
  }

  @keyframes navLinkFade {
    from {
      opacity: 0;
      transform: translateX(-50px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }

  .sticky-header {
    position: fixed;
    top: 0;
    width: 100%;
    height: 120px;
    z-index: 1000; /* Ajuste conforme necessário para garantir que o menu fique acima de outros elementos */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
    transition:
      background-color 0.3s ease-in-out,
      height 0.3s ease-in-out; /* Adicione uma transição suave para a mudança de cor, se desejar */
  }

  .sticky-header.sticky {
    height: 80px; /* Altura do header ao rolar a página */
    transition: height 0.5s ease-in-out;
  }

  .sticky {
    background-color: black; /* Adicione a cor de fundo desejada quando o menu estiver fixo */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
  }

  .logo-img {
    max-width: 150px; /* Tamanho inicial da largura da imagem do logo */
    max-height: 150px; /* Tamanho inicial da altura da imagem do logo */
    transition:
      max-width 0.3s ease-in-out,
      max-height 0.3s ease-in-out;
  }

  .logo-img.shrink {
    max-width: 100px; /* Tamanho desejado para a largura da imagem do logo ao rolar */
    max-height: 100px; /* Tamanho desejado para a altura da imagem do logo ao rolar */
  }

  /* ================== 🔴 end: Menu area =============== */
  /* ================== 🔴 end: header ================== */

  #buttom-1 {
    margin-top: 80px;
    z-index: 1;
    cursor: pointer;
    background-color: hsl(0, 60%, 50%);
    color: white;
    font-size: 16px;
    text-decoration: none;
    font-weight: 500;
    letter-spacing: 1px;
    padding: 10px 15px;
    border-radius: 10px;
    max-width: 300px;
    text-align: center;
    transition: 0.5s ease;
  }

  /* 🟢 ini: about us */

  .section-container {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 100%;
    padding: 0;
  }

  .professionalCard {
    overflow: hidden;
    display: flex;
    max-width: 50%;
    justify-content: center;
    margin: 0px 20px 20px 20px;
    border-radius: 10px;
    background: #e0e0e0;
    box-shadow:
      20px 20px 60px #bebebe,
      -20px -10px 40px #ffffff;
  }

  .container-info {
    width: 100%;
    position: relative;
    padding: 30px;
    overflow: hidden;
    border-radius: 15px;
  }

  .image-box {
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 7px;
    width: 100%;
    height: 300px;
    background-image: url(./card-img.png);
    background-position: top center;
    background-repeat: no-repeat;
    background-size: cover;
  }

  .nomeAdv {
    font-size: 22px;
    font-weight: 700;
    padding-top: 30px;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .registroOAB {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .especialidadeArea {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .atendimento {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 100%;
  }

  footer {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    background-color: black;
  }

  .footer-col {
    width: 100%;
    display: flex;
    flex-direction: column;
    justify-content: left;
    align-items: left;
    text-align: left;
  }

  /* 🔴 end: about us */
  /* 🟢 */
}

@media screen and (min-width: 769px) and (max-width: 1279px) {
  html,
  body {
    overflow-x: hidden;
  }

  body {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .general-container2 {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    margin: auto;
  }

  .inicio,
  .sobre,
  .servicos {
    max-width: 1279px;
    display: flex;
    justify-content: center;
  }

  /* 🟢 ini: imagem background */

  .container-img {
    z-index: 0;
    position: absolute;
    background-image: url(./background-image1.jpg);
    overflow: hidden;
    background-repeat: no-repeat;
    background-size: cover;
    background-position: top center;
    width: 100%;
    opacity: 0.15;
  }

  /* 🔴 end: imagem background */

  /* ================== 🟢 ini: header ================== */

  header {
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 10px;
    background-color: rgba(0, 0, 0, 0.225);
    backdrop-filter: blur(3px); /* Adicione o efeito de desfoque */
  }

  nav > a,
  .social-icons > a {
    color: white;
    text-decoration: none;
    padding: 10px;
  }

  nav > a:hover {
    color: white;
    text-decoration: none;
    padding: 10px;
  }

  .social-icons > a:hover {
    border-radius: 5px;
  }

  .social-icons > a:hover:first-child {
    background: #128c7e;
    /* fallback for old browsers */
    background: -webkit-linear-gradient(125deg, #128c7e, #075e54);
    /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(125deg, #128c7e, #075e54);
    /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  }

  .social-icons > a:hover {
    background: #405de6;
    /* fallback for old browsers */
    background: -webkit-linear-gradient(125deg, #405de6, #e1306c);
    /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(125deg, #405de6, #e1306c);
    /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  }

  .social-icons > a:hover:last-child {
    background: #4267b2;
    /* fallback for old browsers */
    background: -webkit-linear-gradient(125deg, #4267b2, #4267b2);
    /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(125deg, #4267b2, #4267b2);
    /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  }

  .nav-list {
    background-color: transparent;
  }

  .nav-list a {
    text-decoration: none;
    font-size: 18px;
    font-weight: 600;
    padding: 0 5px 5px 5px;
    margin: 0 5px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
    color: #e0e0e0;
  }

  .nav-list a:hover {
    text-decoration: none;
    font-size: 18px;
    font-weight: 600;
    padding: 0 5px 5px 5px;
    margin: 0 5px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
    /* color: #e0e0e0; */
    color: #2856b8;
    cursor: pointer;
  }

  .nav-list a.active {
    color: #2856b8; /* Cor azul para o link ativo */
  }

  .logo {
    text-align: center;
  }

  .mobile-menu {
    display: none;
  }

  #container-closeMenu {
    display: none;
  }

  #close-menu {
    display: none;
  }

  .container-img,
  #inicio {
    height: 800px;
  }

  /* ================== 🟢 ini: Menu area ================== */

  /*         .nav-list {
            display: flex;
            list-style: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border-radius: 0;
            background-color: rgb(241, 241, 241);
            flex-direction: column;
            transform: translateX(+100%);
            transition: transform 0.3s ease-in;
            z-index: 9999999999999999;
        }
    
        .nav-list.active {
            transform: translateX(0px);
        } */

  /*         @keyframes navLinkFade {
            from {
                opacity: 0;
                transform:  translateX(-50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        } */

  .sticky-header {
    position: fixed;
    top: 0;
    width: 100%;
    height: 120px;
    z-index: 1000; /* Ajuste conforme necessário para garantir que o menu fique acima de outros elementos */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
    transition:
      background-color 0.3s ease-in-out,
      height 0.3s ease-in-out; /* Adicione uma transição suave para a mudança de cor, se desejar */
  }

  .sticky-header.sticky {
    height: 80px; /* Altura do header ao rolar a página */
    transition: height 0.5s ease-in-out;
  }

  .sticky {
    background-color: black; /* Adicione a cor de fundo desejada quando o menu estiver fixo */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
  }

  .logo-img {
    max-width: 150px; /* Tamanho inicial da largura da imagem do logo */
    max-height: 150px; /* Tamanho inicial da altura da imagem do logo */
    transition:
      max-width 0.3s ease-in-out,
      max-height 0.3s ease-in-out;
  }

  .logo-img.shrink {
    max-width: 100px; /* Tamanho desejado para a largura da imagem do logo ao rolar */
    max-height: 100px; /* Tamanho desejado para a altura da imagem do logo ao rolar */
  }

  /* ================== 🔴 end: Menu area =============== */
  /* ================== 🔴 end: header ================== */

  #buttom-1 {
    margin-top: 80px;
    z-index: 1;
    cursor: pointer;
    background-color: hsl(0, 60%, 50%);
    color: white;
    font-size: 16px;
    text-decoration: none;
    font-weight: 500;
    letter-spacing: 1px;
    padding: 10px 15px;
    border-radius: 10px;
    max-width: 300px;
    text-align: center;
    transition: 0.5s ease;
  }

  #buttom-1:hover {
    scale: 1.1;
  }

  #quote {
    font-size: 36px;
    line-height: 3.5rem;
  }

  #subquote {
    font-size: 16px;
  }

  /* 🟢 ini: about us */
  .section-container {
    display: flex;
    justify-content: center;
    width: 100%;
    padding: 0 40px;
  }

  .professionalCard {
    width: 25%;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: center;
    margin: 0px 20px 20px 20px;
    border-radius: 10px;
    background: #e0e0e0;
    box-shadow:
      20px 20px 60px #bebebe,
      -20px -10px 40px #ffffff;
  }

  .container-info {
    width: 100%;
    position: relative;
    padding: 30px;
    overflow: hidden;
    border-radius: 15px;
  }

  .image-box {
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 7px;
    width: 100%;
    height: 300px;
    background-image: url(./card-img.png);
    background-position: top center;
    background-repeat: no-repeat;
    background-size: cover;
  }

  .nomeAdv {
    font-size: 22px;
    font-weight: 700;
    padding-top: 30px;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .registroOAB {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .especialidadeArea {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .text-container {
    width: 75%; /* ou o valor desejado */
    padding: 20px;
  }

  .tittleSection {
    font-size: 24px;
    font-weight: bold;
  }

  .subtittle,
  .experiencias {
    padding-left: 0;
    margin-bottom: 5px;
  }

  .container-formacoes {
    width: 100%;
    padding: 0 40px;
  }

  .servicos {
    flex-direction: column;
  }

  footer {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    background-color: black;
  }

  .atendimento {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 100%;
  }

  .container-btn {
    display: flex;
    flex-direction: row;
  }

  #btn-1 {
    margin-right: 30px;
  }

  footer {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    background-color: black;
  }

  /* 🔴 end: about us */
  /* 🟢 */
}

@media screen and (min-width: 1280px) {
  html,
  body {
    overflow-x: hidden;
  }

  body {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .general-container2 {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    margin: auto;
  }

  .inicio,
  .sobre,
  .servicos {
    max-width: 1279px;
  }

  /* 🟢 ini: imagem background */

  .container-img {
    z-index: 0;
    position: absolute;
    background-image: url(./background-image1.jpg);
    overflow: hidden;
    background-repeat: no-repeat;
    background-size: cover;
    background-position: top center;
    width: 100%;
    opacity: 0.15;
  }

  /* 🔴 end: imagem background */

  /* ================== 🟢 ini: header ================== */

  header {
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 10px;
    background-color: rgba(0, 0, 0, 0.225);
    backdrop-filter: blur(3px); /* Adicione o efeito de desfoque */
  }

  nav > a,
  .social-icons > a {
    color: white;
    text-decoration: none;
    padding: 10px;
  }

  nav > a:hover {
    color: white;
    text-decoration: none;
    padding: 10px;
  }

  .social-icons > a:hover {
    border-radius: 5px;
  }

  .social-icons > a:hover:first-child {
    background: #128c7e;
    /* fallback for old browsers */
    background: -webkit-linear-gradient(125deg, #128c7e, #075e54);
    /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(125deg, #128c7e, #075e54);
    /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  }

  .social-icons > a:hover {
    background: #405de6;
    /* fallback for old browsers */
    background: -webkit-linear-gradient(125deg, #405de6, #e1306c);
    /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(125deg, #405de6, #e1306c);
    /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  }

  .social-icons > a:hover:last-child {
    background: #4267b2;
    /* fallback for old browsers */
    background: -webkit-linear-gradient(125deg, #4267b2, #4267b2);
    /* Chrome 10-25, Safari 5.1-6 */
    background: linear-gradient(125deg, #4267b2, #4267b2);
    /* W3C, IE 10+/ Edge, Firefox 16+, Chrome 26+, Opera 12+, Safari 7+ */
  }

  .nav-list {
    background-color: transparent;
  }

  .nav-list a {
    text-decoration: none;
    font-size: 18px;
    font-weight: 600;
    padding: 0 5px 5px 5px;
    margin: 0 5px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
    color: #e0e0e0;
  }

  .nav-list a:hover {
    text-decoration: none;
    font-size: 18px;
    font-weight: 600;
    padding: 0 5px 5px 5px;
    margin: 0 5px;
    border-bottom: 1px solid #2856b8;
    /* color: #e0e0e0; */
    color: #2856b8;
    cursor: pointer;
  }

  .nav-list a.active {
    color: #007bff; /* Cor azul para o link ativo */
    border-bottom: 1px solid #2856b8;
  }

  .logo {
    text-align: center;
  }

  .mobile-menu {
    display: none;
  }

  #container-closeMenu {
    display: none;
  }

  #close-menu {
    display: none;
  }

  .container-img,
  #inicio {
    height: 85vh;
  }

  /* ================== 🟢 ini: Menu area ================== */

  /*         .nav-list {
            display: flex;
            list-style: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border-radius: 0;
            background-color: rgb(241, 241, 241);
            flex-direction: column;
            transform: translateX(+100%);
            transition: transform 0.3s ease-in;
            z-index: 9999999999999999;
        }
    
        .nav-list.active {
            transform: translateX(0px);
        } */

  /*         @keyframes navLinkFade {
            from {
                opacity: 0;
                transform:  translateX(-50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        } */

  .sticky-header {
    position: fixed;
    top: 0;
    width: 100%;
    height: 120px;
    z-index: 1000; /* Ajuste conforme necessário para garantir que o menu fique acima de outros elementos */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
    transition:
      background-color 0.3s ease-in-out,
      height 0.3s ease-in-out; /* Adicione uma transição suave para a mudança de cor, se desejar */
  }

  .sticky-header.sticky {
    height: 80px; /* Altura do header ao rolar a página */
    transition: height 0.5s ease-in-out;
  }

  .sticky {
    background-color: black; /* Adicione a cor de fundo desejada quando o menu estiver fixo */
    box-shadow: 0px 2px 5px rgba(0, 0, 0, 0.1); /* Adicione sombra se desejar */
  }

  .logo-img {
    max-width: 150px; /* Tamanho inicial da largura da imagem do logo */
    max-height: 150px; /* Tamanho inicial da altura da imagem do logo */
    transition:
      max-width 0.3s ease-in-out,
      max-height 0.3s ease-in-out;
  }

  .logo-img.shrink {
    max-width: 100px; /* Tamanho desejado para a largura da imagem do logo ao rolar */
    max-height: 100px; /* Tamanho desejado para a altura da imagem do logo ao rolar */
  }

  /* ================== 🔴 end: Menu area =============== */
  /* ================== 🔴 end: header ================== */

  #buttom-1 {
    margin-top: 80px;
    z-index: 1;
    cursor: pointer;
    background-color: hsl(0, 60%, 50%);
    color: white;
    font-size: 16px;
    text-decoration: none;
    font-weight: 500;
    letter-spacing: 1px;
    padding: 10px 15px;
    border-radius: 10px;
    max-width: 300px;
    text-align: center;
    transition: 0.5s ease;
  }

  #buttom-1:hover {
    scale: 1.1;
  }

  #quote {
    font-size: 46px;
    line-height: 3.5rem;
  }

  #subquote {
    font-size: 20px;
  }

  /* 🟢 ini: about us */
  .section-container {
    display: flex;
    justify-content: center;
    width: 100%;
    padding: 0 40px;
  }

  .professionalCard {
    width: 25%;

    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: center;
    margin: 0px 20px 20px 20px;
    border-radius: 10px;
    background: #e0e0e0;
    box-shadow:
      20px 20px 60px #bebebe,
      -20px -10px 40px #ffffff;
  }

  .container-info {
    width: 100%;
    position: relative;
    padding: 30px;
    overflow: hidden;
    border-radius: 15px;
  }

  .image-box {
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 7px;
    width: 100%;
    height: 300px;
    background-image: url(./card-img.png);
    background-position: top center;
    background-repeat: no-repeat;
    background-size: cover;
  }

  .nomeAdv {
    font-size: 22px;
    font-weight: 700;
    padding-top: 30px;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .registroOAB {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .especialidadeArea {
    font-size: 12px;
    font-weight: 400;
    letter-spacing: 0.5px;
    padding-left: 5px;
  }

  .text-container {
    width: 75%; /* ou o valor desejado */
    padding: 20px;
  }

  .tittleSection {
    font-size: 24px;
    font-weight: bold;
  }

  .subtittle,
  .experiencias {
    padding-left: 0;
    margin-bottom: 5px;
  }

  .container-formacoes {
    width: 100%;
    padding: 0 40px;
  }

  .atendimento {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    width: 100%;
  }

  .container-btn {
    display: flex;
    flex-direction: row;
  }

  #btn-1 {
    margin-right: 30px;
  }

  footer {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    background-color: black;
  }

  /* 🔴 end: about us */
  /* 🟢 */
}
```

## File: repomix.config.json
```json
{
  "$schema": "https://repomix.com/schemas/latest/schema.json",
  "input": {
    "maxFileSize": 52428800
  },
  "output": {
    "filePath": "repomix-output.md",
    "style": "markdown",
    "filePathStyle": "target-relative",
    "parsableStyle": false,
    "fileSummary": true,
    "directoryStructure": true,
    "files": true,
    "removeComments": false,
    "removeEmptyLines": false,
    "compress": false,
    "topFilesLength": 5,
    "showLineNumbers": false,
    "truncateBase64": false,
    "copyToClipboard": false,
    "includeFullDirectoryStructure": false,
    "tokenCountTree": false,
    "git": {
      "sortByChanges": true,
      "sortByChangesMaxCommits": 100,
      "includeDiffs": false,
      "includeLogs": false,
      "includeLogsCount": 50
    }
  },
  "include": [],
  "ignore": {
    "useGitignore": true,
    "useDotIgnore": true,
    "useDefaultPatterns": true,
    "customPatterns": []
  },
  "security": {
    "enableSecurityCheck": true
  },
  "tokenCount": {
    "encoding": "o200k_base"
  }
}
```

## File: script.js
```javascript
/* Advocacia Machado · Redesign 2026.
   Sem dependências externas. Prévia protegida contra contatos acidentais. */
(() => {
  "use strict";

  const root = document.documentElement;
  const body = document.body;
  const header = document.querySelector(".site-header");
  const menuToggle = document.querySelector(".menu-toggle");
  const navigation = document.querySelector(".site-nav");
  const overlay = document.querySelector(".nav-overlay");
  const toast = document.getElementById("preview-toast");
  const toastClose = toast?.querySelector("button");
  const year = document.getElementById("current-year");
  const previewMode = root.dataset.previewMode !== "false";
  let toastTimeout;
  let returnFocusTo = null;

  if (year) year.textContent = String(new Date().getFullYear());
  root.classList.toggle(
    "reduced-motion",
    window.matchMedia("(prefers-reduced-motion: reduce)").matches,
  );

  /* Caso as imagens locais ainda não tenham sido copiadas, mostrar fallback. */
  document
    .querySelectorAll(".brand__mark img, .portrait__img")
    .forEach((img) => {
      const markMissing = () => img.parentElement?.classList.add("is-missing");
      img.addEventListener("error", markMissing, { once: true });
      if (img.complete && img.naturalWidth === 0) markMissing();
    });

  const updateHeader = () =>
    header?.classList.toggle("is-scrolled", window.scrollY > 25);
  updateHeader();
  window.addEventListener("scroll", updateHeader, { passive: true });

  const focusableItems = () =>
    navigation?.querySelectorAll("a[href], button:not([disabled])") ?? [];
  const setMenu = (open) => {
    if (!menuToggle || !navigation) return;
    body.classList.toggle("menu-open", open);
    menuToggle.setAttribute("aria-expanded", String(open));
    menuToggle.setAttribute(
      "aria-label",
      open ? "Fechar menu de navegação" : "Abrir menu de navegação",
    );
    if (open) {
      returnFocusTo = document.activeElement;
      requestAnimationFrame(() => focusableItems()[0]?.focus());
    } else {
      returnFocusTo?.focus?.();
      returnFocusTo = null;
    }
  };

  menuToggle?.addEventListener("click", () =>
    setMenu(!body.classList.contains("menu-open")),
  );
  overlay?.addEventListener("click", () => setMenu(false));
  navigation?.querySelectorAll("a").forEach((a) =>
    a.addEventListener("click", () => {
      if (body.classList.contains("menu-open")) setMenu(false);
    }),
  );
  document.addEventListener("keydown", (event) => {
    if (event.key === "Escape") {
      if (body.classList.contains("menu-open")) setMenu(false);
      if (toast?.classList.contains("is-open")) hideToast();
    }
    if (event.key !== "Tab" || !body.classList.contains("menu-open")) return;
    const items = Array.from(focusableItems());
    const first = menuToggle;
    const last = items.at(-1);
    if (
      event.shiftKey &&
      (document.activeElement === items[0] || document.activeElement === first)
    ) {
      event.preventDefault();
      last?.focus();
    } else if (!event.shiftKey && document.activeElement === last) {
      event.preventDefault();
      first?.focus();
    }
  });
  window.addEventListener("resize", () => {
    if (window.innerWidth > 1020 && body.classList.contains("menu-open"))
      setMenu(false);
  });

  /* Um cartão expandido por vez, preservando o <details> nativo. */
  document.querySelectorAll(".practice-grid, .faq-list").forEach((group) => {
    const details = [...group.querySelectorAll("details")];
    details.forEach((item) =>
      item.addEventListener("toggle", () => {
        if (!item.open) return;
        details.forEach((other) => {
          if (other !== item) other.open = false;
        });
      }),
    );
  });

  /* Revelações suaves, com fallback visível se IntersectionObserver falhar. */
  const reveals = document.querySelectorAll("[data-reveal]");
  if (
    "IntersectionObserver" in window &&
    !root.classList.contains("reduced-motion")
  ) {
    const revealObserver = new IntersectionObserver(
      (entries, observer) => {
        for (const entry of entries) {
          if (entry.isIntersecting) {
            entry.target.classList.add("is-visible");
            observer.unobserve(entry.target);
          }
        }
      },
      { rootMargin: "0px 0px -25px 0px", threshold: 0.07 },
    );
    reveals.forEach((el) => revealObserver.observe(el));
    root.classList.add("has-js");
  }

  /* Destaque contextual da navegação. */
  const navLinks = [...document.querySelectorAll(".nav-link")];
  const sections = [...document.querySelectorAll("main section[id]")];
  if ("IntersectionObserver" in window) {
    const activeObserver = new IntersectionObserver(
      (entries) => {
        const visible = entries
          .filter((e) => e.isIntersecting)
          .sort((a, b) => b.intersectionRatio - a.intersectionRatio);
        if (!visible.length) return;
        const activeId = visible[0].target.id;
        navLinks.forEach((link) => {
          const active = link.getAttribute("href") === `#${activeId}`;
          link.classList.toggle("is-active", active);
          if (active) link.setAttribute("aria-current", "location");
          else link.removeAttribute("aria-current");
        });
      },
      { rootMargin: "-18% 0px -60% 0px", threshold: 0 },
    );
    sections.forEach((section) => activeObserver.observe(section));
  }

  function hideToast() {
    toast?.classList.remove("is-open");
    window.clearTimeout(toastTimeout);
  }
  function showToast() {
    if (!toast) return;
    window.clearTimeout(toastTimeout);
    toast.classList.add("is-open");
    toastTimeout = window.setTimeout(hideToast, 6500);
  }
  toastClose?.addEventListener("click", hideToast);

  /* MODO DE PORTFÓLIO: links externos não devem gerar chamadas ao cliente.
     Para colocar no domínio oficial, valide contato e alterações e defina
     data-preview-mode="false" no elemento <html> do index.html. */
  if (previewMode) {
    document.querySelectorAll('a[data-contact="true"]').forEach((link) => {
      link.addEventListener("click", (event) => {
        event.preventDefault();
        showToast();
      });
      link.setAttribute("title", "Contato desativado na prévia de portfólio");
    });
  }
})();
```

## File: style.css
```css
/* Advocacia Machado · Redesign 2026 — HTML/CSS/JS independentes.
   Estética editorial, responsividade, acessibilidade e movimento reduzido. */
:root {
  --ink: #172126;
  --night: #10191d;
  --night-2: #19262b;
  --cream: #f3f0ea;
  --paper: #faf8f3;
  --white: #fffefd;
  --muted: #667075;
  --gold: #bea783;
  --gold-dark: #987a50;
  --stroke: #dcd9d1;
  --font-body: "Manrope", Arial, sans-serif;
  --font-display: "Cormorant Garamond", Georgia, serif;
  --container: 1240px;
  --header-height: 92px;
}
*,
*::before,
*::after {
  box-sizing: border-box;
}
html {
  scroll-behavior: smooth;
  scroll-padding-top: 112px;
}
body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font: 400 14px/1.75 var(--font-body);
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}
body.menu-open {
  overflow: hidden;
}
::selection {
  background: #c7b390;
  color: var(--night);
}
a {
  color: inherit;
  text-decoration: none;
}
button,
input {
  font: inherit;
}
button {
  cursor: pointer;
}
img,
svg {
  display: block;
}
img {
  max-width: 100%;
}
svg.icon {
  height: 20px;
  width: 20px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.65;
  stroke-linecap: round;
  stroke-linejoin: round;
  flex: none;
}
.svg-sprite {
  position: absolute;
  width: 0;
  height: 0;
  overflow: hidden;
}
:focus-visible {
  outline: 2px solid var(--gold);
  outline-offset: 5px;
}
.container {
  width: min(var(--container), calc(100% - 100px));
  margin-inline: auto;
}
.skip-link {
  position: fixed;
  left: 12px;
  top: -80px;
  z-index: 500;
  color: var(--night);
  background: var(--gold);
  padding: 10px 16px;
  border-radius: 4px;
}
.skip-link:focus {
  top: 10px;
}
/* Microbar + navegação */
.topline {
  height: 39px;
  background: #0b1114;
  color: #cbc6bb;
  font-size: 9px;
  line-height: 1;
  letter-spacing: 0.17em;
  font-weight: 700;
}
.topline__inner {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.topline__dot {
  display: inline-block;
  width: 3px;
  height: 3px;
  margin: 0 11px 2px;
  border-radius: 50%;
  background: var(--gold);
}
.topline__aside {
  color: #a49e91;
  text-transform: uppercase;
}
.site-header {
  position: absolute;
  top: 39px;
  left: 0;
  width: 100%;
  z-index: 100;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  transition:
    background 0.3s,
    box-shadow 0.3s;
}
.site-header.is-scrolled {
  position: fixed;
  top: 0;
  background: rgba(16, 25, 29, 0.96);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
}
.header__inner {
  height: var(--header-height);
  display: flex;
  align-items: center;
  gap: 25px;
  justify-content: space-between;
}
.brand {
  display: inline-flex;
  align-items: center;
  flex: none;
  gap: 12px;
  color: white;
}
.brand__mark {
  position: relative;
  width: 52px;
  height: 52px;
  display: grid;
  place-items: center;
  overflow: hidden;
}
.brand__mark img {
  height: 48px;
  width: 48px;
  object-fit: contain;
  position: relative;
  z-index: 1;
}
.brand__fallback {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  font: 500 24px/1 var(--font-display);
  color: var(--gold);
  border: 1px solid rgba(190, 167, 131, 0.45);
}
.brand__mark:has(img:not([src])) .brand__fallback,
.brand__mark.is-missing .brand__fallback {
  z-index: 2;
}
.brand__text {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.brand__text strong {
  font-size: 12px;
  font-weight: 800;
  line-height: 1.3;
  letter-spacing: 0.12em;
  white-space: nowrap;
}
.brand__text small {
  font-size: 8px;
  line-height: 1.5;
  font-weight: 600;
  letter-spacing: 0.29em;
  color: #d6c5a8;
}
.site-nav {
  margin-left: auto;
  display: flex;
  gap: clamp(16px, 2.1vw, 32px);
  align-items: center;
}
.nav-link {
  position: relative;
  font-size: 11px;
  font-weight: 700;
  color: #e1e4e3;
  white-space: nowrap;
  padding: 14px 0;
  transition: color 0.2s;
}
.nav-link::after {
  content: "";
  position: absolute;
  left: 0;
  right: 100%;
  bottom: 10px;
  height: 1px;
  background: var(--gold);
  transition: right 0.25s;
}
.nav-link:hover,
.nav-link.is-active {
  color: var(--gold);
}
.nav-link:hover::after,
.nav-link.is-active::after {
  right: 0;
}
.header-contact {
  padding: 12px 18px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  border: 1px solid rgba(190, 167, 131, 0.75);
  color: #f8efe0;
  font-size: 10px;
  font-weight: 700;
  white-space: nowrap;
  letter-spacing: 0.015em;
  transition:
    background 0.2s,
    color 0.2s;
}
.header-contact .icon {
  height: 14px;
  width: 14px;
}
.header-contact:hover {
  background: var(--gold);
  color: var(--night);
}
.menu-toggle,
.nav-overlay,
.nav-mobile-cta {
  display: none;
}
/* Componentes textuais */
.eyebrow {
  margin: 0 0 23px;
  display: flex;
  gap: 11px;
  align-items: center;
  color: var(--gold-dark);
  font-size: 10px;
  font-weight: 800;
  line-height: 1.45;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}
.eyebrow--light {
  color: var(--gold);
}
.eyebrow__line {
  display: inline-block;
  width: 29px;
  height: 1px;
  background: currentColor;
  flex: none;
}
.eyebrow__separator {
  opacity: 0.55;
  padding-inline: 3px;
}
h1,
h2,
h3,
p {
  overflow-wrap: break-word;
}
h1,
h2,
h3 {
  margin: 0;
}
h1,
h2 {
  font-family: var(--font-display);
  font-weight: 500;
  letter-spacing: -0.035em;
}
h1 em,
h2 em,
h3 em {
  font-weight: 400;
  font-style: italic;
}
h2 {
  font-size: clamp(53px, 6vw, 88px);
  line-height: 0.97;
}
p {
  margin: 0;
}
.section {
  padding-block: 124px;
}
.section-heading {
  margin-bottom: 58px;
}
.section-heading h2 em,
.profile-content h2 em,
.faq-intro h2 em {
  color: #a08865;
}
.section-heading--two-col {
  display: grid;
  grid-template-columns: 1.15fr 0.85fr;
  gap: 70px;
  align-items: end;
}
.section-heading__intro {
  max-width: 420px;
  padding-bottom: 4px;
  color: #61696b;
  font-size: 14px;
  line-height: 1.9;
}
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 38px;
  padding: 17px 21px;
  min-height: 56px;
  font-size: 11px;
  font-weight: 800;
  transition:
    background 0.2s,
    color 0.2s,
    transform 0.2s;
}
.btn:hover {
  transform: translateY(-3px);
}
.btn--gold {
  background: var(--gold);
  color: #111a1c;
}
.btn--gold:hover {
  background: #d2bd9c;
}
.btn .icon,
.text-link .icon {
  width: 18px;
  height: 18px;
}
.text-link {
  display: inline-flex;
  gap: 18px;
  align-items: center;
  width: max-content;
  max-width: 100%;
  padding: 9px 0 12px;
  border-bottom: 1px solid var(--ink);
  color: var(--ink);
  font-size: 11px;
  font-weight: 800;
  transition:
    gap 0.2s,
    color 0.2s;
}
.text-link:hover {
  gap: 26px;
  color: var(--gold-dark);
}
.text-link--light {
  color: #f3efe6;
  border-color: #988c7c;
}
/* Hero editorial */
.hero {
  position: relative;
  min-height: 790px;
  background: var(--night);
  color: var(--white);
  isolation: isolate;
  overflow: hidden;
}
.hero__texture {
  position: absolute;
  inset: 0;
  z-index: -1;
  background:
    radial-gradient(
      ellipse 65% 75% at 92% 12%,
      rgba(129, 129, 112, 0.07),
      transparent 75%
    ),
    linear-gradient(
      115deg,
      transparent 47%,
      rgba(255, 255, 255, 0.014) 47.3%,
      transparent 47.6%
    );
}
.hero__grid {
  min-height: 790px;
  padding-top: calc(var(--header-height) + 75px);
  padding-bottom: 115px;
  display: grid;
  grid-template-columns: minmax(0, 1.05fr) minmax(0, 0.95fr);
  align-items: center;
  gap: clamp(34px, 5vw, 84px);
}
.hero__copy {
  position: relative;
  z-index: 3;
  padding-bottom: 20px;
}
.hero h1 {
  font-size: clamp(68px, 7.7vw, 117px);
  line-height: 0.91;
  max-width: 750px;
  white-space: nowrap;
}
.hero h1 em {
  color: var(--gold);
}
.hero__description {
  margin: 34px 0 32px;
  max-width: 440px;
  color: #c7ccca;
  font-size: 14px;
  line-height: 1.95;
}
.hero__actions {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 32px;
}
.hero__footnote {
  margin-top: 65px;
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 10px;
  color: #9ca6a8;
  line-height: 1.65;
}
.hero__footnote-mark {
  width: 27px;
  height: 1px;
  background: var(--gold);
}
.hero__visual {
  position: relative;
  align-self: stretch;
  min-height: 575px;
  display: flex;
  align-items: end;
  justify-content: center;
}
.hero__visual::before {
  content: "";
  position: absolute;
  inset: 12% -3% 0 12%;
  border: 1px solid rgba(190, 167, 131, 0.29);
  pointer-events: none;
}
.portrait__pattern {
  position: absolute;
  inset: 0 -42% 0 -10%;
  background:
    linear-gradient(90deg, #10191d 2%, rgba(16, 25, 29, 0.3) 60%, #10191d 100%),
    url("background-image1.jpg") center/cover no-repeat;
  opacity: 0.29;
  filter: grayscale(0.8);
}
.portrait__frame {
  position: relative;
  height: 92%;
  width: min(100%, 460px);
  display: flex;
  justify-content: center;
  align-items: end;
  overflow: hidden;
  background: linear-gradient(140deg, #344042 0%, #172126 48%, #10191d 100%);
  border-bottom: 2px solid rgba(190, 167, 131, 0.55);
  box-shadow: 0 40px 90px rgba(0, 0, 0, 0.23);
}
.portrait__frame::after {
  position: absolute;
  content: "";
  inset: 0;
  background: linear-gradient(
    0deg,
    rgba(16, 25, 29, 0.85) 0%,
    transparent 24%,
    transparent 75%,
    rgba(16, 25, 29, 0.12)
  );
  pointer-events: none;
}
.portrait__img {
  position: relative;
  z-index: 1;
  height: 100%;
  width: 100%;
  object-fit: cover;
  object-position: center 20%;
}
.portrait__fallback {
  position: absolute;
  font: 500 clamp(190px, 24vw, 380px)/1 var(--font-display);
  letter-spacing: -0.12em;
  color: #465054;
  transform: translate(-16px, 16px);
}
.portrait__frame:has(.portrait__img:not([src])) .portrait__fallback,
.portrait__frame.is-missing .portrait__fallback {
  z-index: 1;
}
.portrait__plate {
  position: absolute;
  bottom: -29px;
  left: -18px;
  z-index: 3;
  width: max-content;
  max-width: calc(100% + 15px);
  padding: 19px 24px;
  background: var(--cream);
  color: var(--night);
  display: flex;
  align-items: center;
  gap: 18px;
  box-shadow: 0 12px 28px #0002;
}
.portrait__plate-rule {
  width: 2px;
  height: 38px;
  background: var(--gold-dark);
}
.portrait__plate strong {
  display: block;
  font: 500 29px/1 var(--font-display);
  letter-spacing: -0.01em;
}
.portrait__plate span:not(.portrait__plate-rule) {
  display: block;
  margin-top: 4px;
  color: #6b6a66;
  font-size: 9px;
  letter-spacing: 0.07em;
}
.portrait__vertical {
  position: absolute;
  right: -15px;
  top: 45%;
  writing-mode: vertical-rl;
  letter-spacing: 0.27em;
  font-size: 8px;
  font-weight: 700;
  color: var(--gold);
}
.hero__scroll {
  position: absolute;
  left: max(50px, calc((100vw - var(--container)) / 2));
  bottom: 35px;
  display: flex;
  align-items: center;
  gap: 13px;
  font-size: 8px;
  font-weight: 700;
  letter-spacing: 0.24em;
  color: #9aa19e;
}
.hero__scroll-line {
  width: 32px;
  height: 1px;
  background: #84908d;
}
/* Identification */
.identity-strip {
  background: #e9e4d9;
}
.identity-strip__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
.identity-strip__grid > div {
  display: flex;
  align-items: center;
  gap: 23px;
  padding: 32px 40px 32px 0;
}
.identity-strip__grid > div + div {
  border-left: 1px solid #d0cac0;
  padding-left: 38px;
}
.identity-strip__index {
  align-self: start;
  color: #9b896f;
  font: 500 18px/1 var(--font-display);
}
.identity-strip__grid strong {
  display: block;
  font-size: 12px;
  font-weight: 800;
  margin-bottom: 4px;
}
.identity-strip__grid small {
  display: block;
  font-size: 10px;
  line-height: 1.6;
  color: #77726a;
}
/* Áreas de atuação */
.practice-section {
  background: var(--paper);
}
.practice-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
}
.practice-card {
  border: 1px solid #dfddd5;
  background: var(--white);
  min-width: 0;
  transition:
    border 0.25s,
    box-shadow 0.25s;
}
.practice-card:hover,
.practice-card[open] {
  border-color: #bba789;
  box-shadow: 0 9px 25px rgba(36, 35, 31, 0.05);
}
.practice-card summary {
  display: grid;
  grid-template-columns: 38px 1fr 28px;
  align-items: center;
  gap: 19px;
  min-height: 119px;
  padding: 25px 25px;
  list-style: none;
  cursor: pointer;
}
.practice-card summary::-webkit-details-marker,
.faq-item summary::-webkit-details-marker {
  display: none;
}
.practice-card__number {
  font: 500 30px/1 var(--font-display);
  color: var(--gold-dark);
  align-self: start;
  padding-top: 7px;
}
.practice-card__body strong {
  display: block;
  font: 600 25px/1.15 var(--font-display);
  letter-spacing: -0.02em;
}
.practice-card__body small {
  display: block;
  margin-top: 9px;
  color: #818581;
  font-size: 10px;
  line-height: 1.7;
}
.practice-card__plus,
.faq-item__icon {
  position: relative;
  width: 25px;
  height: 25px;
  border: 1px solid #d6d5d0;
  border-radius: 50%;
}
.practice-card__plus::before,
.practice-card__plus::after,
.faq-item__icon::before,
.faq-item__icon::after {
  content: "";
  position: absolute;
  height: 1px;
  width: 10px;
  background: currentColor;
  left: 7px;
  top: 11px;
  transition: transform 0.2s;
}
.practice-card__plus::after,
.faq-item__icon::after {
  transform: rotate(90deg);
}
.practice-card[open] .practice-card__plus::after,
.faq-item[open] .faq-item__icon::after {
  transform: rotate(0);
}
.practice-card__detail {
  padding: 0 30px 27px 82px;
  margin-top: -3px;
}
.practice-card__detail p {
  font-size: 12px;
  color: #5c6766;
  line-height: 1.95;
  max-width: 460px;
}
.practice-note {
  margin-top: 27px;
  display: flex;
  gap: 11px;
  align-items: center;
  font-size: 10px;
  line-height: 1.75;
  color: #81817a;
}
.practice-note .icon {
  width: 17px;
  height: 17px;
  color: var(--gold-dark);
}
/* Frase institucional */
.quote-band {
  position: relative;
  background: #e6e0d5;
  padding: 95px 0 92px;
  text-align: center;
}
.quote-band__inner {
  display: flex;
  align-items: center;
  flex-direction: column;
}
.quote-band__star {
  color: var(--gold-dark);
  font-size: 24px;
  line-height: 1;
}
.quote-band p {
  font: 400 clamp(40px, 5vw, 74px)/1.13 var(--font-display);
  letter-spacing: -0.04em;
  max-width: 900px;
  margin: 25px 0 27px;
}
.quote-band__caption {
  color: #8a7d68;
  font-size: 9px;
  font-weight: 800;
  letter-spacing: 0.19em;
}
/* Perfil */
.profile-section {
  background: #f7f5ef;
}
.profile-grid {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: clamp(70px, 8vw, 130px);
  align-items: center;
}
.profile-art {
  height: 680px;
  position: relative;
  padding: 0 46px 40px 0;
}
.profile-art__photo {
  height: 100%;
  width: 100%;
  background:
    linear-gradient(135deg, rgba(20, 30, 33, 0.23), rgba(8, 14, 17, 0.55)),
    url("background-image1.jpg") center/cover no-repeat,
    #293438;
  filter: grayscale(0.72);
}
.profile-art__label {
  position: absolute;
  left: 28px;
  bottom: 0;
  background: var(--night-2);
  color: var(--white);
  padding: 27px 31px 29px;
  min-width: 310px;
}
.profile-art__label span {
  display: block;
  font-size: 9px;
  letter-spacing: 0.18em;
  color: var(--gold);
  font-weight: 800;
}
.profile-art__label strong {
  display: block;
  margin: 8px 0 5px;
  font: 400 37px/1 var(--font-display);
}
.profile-art__label small {
  color: #adb6b6;
  font-size: 11px;
}
.profile-art__corner {
  position: absolute;
  right: 0;
  top: 0;
  width: 70px;
  height: 70px;
  border-top: 1px solid var(--gold-dark);
  border-right: 1px solid var(--gold-dark);
}
.profile-content h2 {
  margin-bottom: 29px;
  font-size: clamp(55px, 5.5vw, 83px);
}
.profile-content p:not(.eyebrow) {
  margin-bottom: 19px;
  max-width: 540px;
  color: #647072;
  font-size: 13px;
  line-height: 1.95;
}
.profile-content p.profile-content__lead {
  color: #2d393d;
  font-size: 14px;
}
.profile-signature {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 24px 0;
  margin-top: 8px;
  margin-bottom: 15px;
  border-top: 1px solid #dedbd1;
  border-bottom: 1px solid #dedbd1;
}
.profile-signature__monogram {
  font: italic 400 42px/0.8 var(--font-display);
  color: var(--gold-dark);
  letter-spacing: -0.06em;
}
.profile-signature strong {
  display: block;
  font-size: 12px;
}
.profile-signature small {
  font-size: 10px;
  color: #798080;
}
/* Linha do tempo */
.timeline-section {
  background: var(--night);
  color: #f1f0eb;
}
.timeline-section .section-heading h2 em {
  color: var(--gold);
}
.timeline-section__intro {
  margin-top: 21px;
  font-size: 13px;
  color: #9ca8a7;
}
.timeline {
  border-top: 1px solid #344044;
}
.timeline__item {
  position: relative;
  display: grid;
  grid-template-columns: 240px 1fr;
  gap: 50px;
  padding: 39px 0;
  border-bottom: 1px solid #344044;
}
.timeline__year {
  font: 400 76px/0.9 var(--font-display);
  color: #c3ad88;
  letter-spacing: -0.045em;
}
.timeline__item > div {
  max-width: 670px;
  padding-right: 35px;
}
.timeline__item small {
  font-size: 9px;
  letter-spacing: 0.18em;
  color: #b0a28d;
  font-weight: 800;
}
.timeline__item h3 {
  font: 500 33px/1.2 var(--font-display);
  margin: 8px 0;
}
.timeline__item p {
  font-size: 12px;
  color: #a5b0ae;
  line-height: 1.85;
}
.timeline__dot {
  position: absolute;
  right: 2px;
  top: 48px;
  width: 7px;
  height: 7px;
  border: 1px solid var(--gold);
  border-radius: 50%;
}
.timeline-disclaimer {
  margin-top: 25px;
  font-size: 10px;
  color: #8a9693;
  max-width: 730px;
}
/* Processo */
.process-section {
  background: var(--cream);
}
.process-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 44px;
}
.process-card__num {
  font: 400 58px/1 var(--font-display);
  color: var(--gold-dark);
}
.process-card__line {
  height: 1px;
  width: 100%;
  background: #c9c4b9;
  margin: 19px 0 26px;
  position: relative;
}
.process-card__line::after {
  position: absolute;
  content: "";
  height: 5px;
  width: 5px;
  right: 0;
  top: -2px;
  background: var(--gold-dark);
  border-radius: 50%;
}
.process-card h3 {
  font: 600 31px/1.15 var(--font-display);
}
.process-card p {
  max-width: 330px;
  margin-top: 14px;
  font-size: 12px;
  line-height: 1.95;
  color: #637071;
}
/* FAQ */
.faq-section {
  background: var(--paper);
}
.faq-grid {
  display: grid;
  grid-template-columns: 0.78fr 1.22fr;
  gap: clamp(65px, 9vw, 150px);
}
.faq-intro h2 {
  margin-bottom: 24px;
}
.faq-intro > p:not(.eyebrow) {
  font-size: 13px;
  max-width: 350px;
  color: #6c7575;
  line-height: 1.9;
  margin-bottom: 26px;
}
.faq-list {
  border-top: 1px solid #d8d8d1;
}
.faq-item {
  border-bottom: 1px solid #d8d8d1;
}
.faq-item summary {
  display: flex;
  gap: 20px;
  align-items: center;
  justify-content: space-between;
  list-style: none;
  padding: 27px 0;
  cursor: pointer;
  font: 600 24px/1.25 var(--font-display);
}
.faq-item__icon {
  width: 25px;
  flex: none;
}
.faq-item > p {
  color: #657073;
  font-size: 12px;
  line-height: 1.9;
  padding: 0 36px 27px 0;
}
/* Contato + footer */
.contact-section {
  padding-block: 125px;
  background: var(--night-2);
  color: #fff;
  position: relative;
  overflow: hidden;
}
.contact-section::before {
  content: "";
  position: absolute;
  width: 600px;
  height: 600px;
  left: -360px;
  bottom: -380px;
  border: 1px solid #41504f;
  border-radius: 50%;
  box-shadow: 0 0 0 100px rgba(200, 180, 143, 0.035);
  pointer-events: none;
}
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 0.92fr;
  align-items: start;
  gap: clamp(65px, 8vw, 135px);
}
.contact-copy h2 {
  font-size: clamp(65px, 6.1vw, 91px);
  margin-bottom: 29px;
}
.contact-copy h2 em {
  color: var(--gold);
}
.contact-copy > p:not(.eyebrow) {
  color: #b5c0bd;
  max-width: 465px;
  font-size: 13px;
  line-height: 2;
  margin-bottom: 45px;
}
.contact-detail {
  display: flex;
  align-items: flex-start;
  gap: 18px;
  margin-top: 24px;
}
.contact-detail > .icon {
  margin-top: 5px;
  color: var(--gold);
}
.contact-detail strong {
  display: block;
  font-size: 11px;
  margin-bottom: 6px;
}
.contact-detail span {
  color: #b2bfbc;
  font-size: 12px;
  line-height: 1.8;
}
.contact-card {
  background: #f3f0ea;
  color: var(--night);
  padding: clamp(30px, 4.5vw, 58px);
}
.contact-card__eyebrow {
  font-size: 9px;
  letter-spacing: 0.2em;
  color: var(--gold-dark);
  font-weight: 800;
}
.contact-card h3 {
  font: 500 clamp(38px, 3.7vw, 53px)/1 var(--font-display);
  margin: 20px 0 35px;
}
.contact-card h3 em {
  color: #9c835f;
}
.contact-card__link {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 20px 0;
  border-bottom: 1px solid #d7d2c8;
  transition:
    background 0.2s,
    padding 0.2s;
}
.contact-card__link:hover {
  padding-left: 7px;
  background: rgba(190, 167, 131, 0.07);
}
.contact-card__link-icon {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border: 1px solid #d6cbb8;
  border-radius: 50%;
  flex: none;
}
.contact-card__link-icon .icon {
  width: 17px;
  height: 17px;
  color: #776248;
}
.contact-card__link > span:nth-child(2) {
  min-width: 0;
  flex: 1;
}
.contact-card__link strong {
  display: block;
  font-size: 12px;
}
.contact-card__link small {
  display: block;
  font-size: 10px;
  color: #7f8582;
  overflow-wrap: anywhere;
}
.contact-card__arrow {
  color: var(--gold-dark);
  width: 16px !important;
  height: 16px !important;
}
.contact-card__note {
  color: #8d8e88;
  font-size: 10px;
  line-height: 1.75;
  margin-top: 25px;
}
.site-footer {
  background: #0b1114;
  color: #e1e7e3;
  padding: 68px 0 27px;
}
.footer-top {
  display: grid;
  grid-template-columns: 1fr 1fr 0.7fr;
  gap: 50px;
  padding-bottom: 65px;
  align-items: start;
}
.brand--footer {
  align-self: start;
}
.footer-top > p {
  color: #9fa9a5;
  font-size: 12px;
}
.footer-links {
  display: grid;
  gap: 8px;
  justify-content: start;
}
.footer-links a {
  font-size: 11px;
  color: #b5bebb;
}
.footer-links a:hover {
  color: var(--gold);
}
.footer-bottom {
  padding-top: 23px;
  border-top: 1px solid #2e3636;
  display: flex;
  justify-content: space-between;
  gap: 25px;
  color: #8b9591;
  font-size: 10px;
}
.preview-note {
  margin-top: 29px;
  padding: 18px 20px;
  border: 1px solid #4b514c;
  display: flex;
  gap: 15px;
  font-size: 10px;
  color: #b4beba;
}
.preview-note strong {
  flex: none;
  color: #d6bb90;
  letter-spacing: 0.13em;
}
html[data-preview-mode="false"] .preview-note {
  display: none;
}
.mobile-contact {
  display: none;
}
.toast {
  position: fixed;
  z-index: 200;
  right: 24px;
  bottom: 26px;
  width: min(430px, calc(100% - 32px));
  background: #f8f5ec;
  border-left: 3px solid var(--gold-dark);
  color: #233033;
  box-shadow: 0 20px 70px rgba(0, 0, 0, 0.3);
  padding: 18px 42px 18px 22px;
  font-size: 11px;
  line-height: 1.75;
  visibility: hidden;
  opacity: 0;
  transform: translateY(15px);
  transition:
    opacity 0.3s,
    transform 0.3s,
    visibility 0.3s;
}
.toast.is-open {
  visibility: visible;
  opacity: 1;
  transform: translateY(0);
}
.toast button {
  position: absolute;
  top: 6px;
  right: 12px;
  border: 0;
  background: none;
  color: #263335;
  font-size: 25px;
  line-height: 1.4;
}
/* Animações progressivas: conteúdo sempre visível sem JavaScript */
html.has-js:not(.reduced-motion) [data-reveal] {
  opacity: 0;
  transform: translateY(20px);
  transition:
    opacity 0.65s ease,
    transform 0.65s cubic-bezier(0.2, 0.7, 0.2, 1);
}
html.has-js:not(.reduced-motion) [data-reveal].is-visible {
  opacity: 1;
  transform: none;
}
@media (max-width: 1180px) {
  .container {
    width: min(var(--container), calc(100% - 76px));
  }
  .header__inner {
    gap: 20px;
  }
  .brand__text strong {
    font-size: 11px;
  }
  .brand__text small {
    font-size: 7px;
  }
  .site-nav {
    gap: 16px;
  }
  .header-contact {
    padding: 11px;
    gap: 6px;
  }
  .hero h1 {
    font-size: clamp(64px, 7vw, 94px);
  }
  .hero__grid {
    gap: 42px;
  }
  .identity-strip__grid > div {
    padding-right: 16px;
  }
  .identity-strip__grid > div + div {
    padding-left: 22px;
  }
}
@media (max-width: 1020px) {
  :root {
    --header-height: 80px;
  }
  .header-contact {
    margin-left: auto;
  }
  .site-nav {
    position: fixed;
    z-index: 105;
    right: 0;
    top: 0;
    width: min(390px, 90vw);
    height: 100dvh;
    display: flex;
    flex-direction: column;
    align-items: stretch;
    justify-content: center;
    gap: 0;
    padding: 100px 34px 80px;
    background: #18262a;
    transform: translateX(104%);
    visibility: hidden;
    transition:
      transform 0.35s,
      visibility 0.35s;
    box-shadow: -30px 0 80px rgba(0, 0, 0, 0.27);
    overflow-y: auto;
  }
  body.menu-open .site-nav {
    transform: translateX(0);
    visibility: visible;
  }
  .site-nav .nav-link {
    font: 500 37px/1.12 var(--font-display);
    padding: 13px 0;
    border-bottom: 1px solid #344144;
    color: white;
  }
  .site-nav .nav-link::after {
    display: none;
  }
  .nav-mobile-cta {
    display: flex;
    align-items: center;
    gap: 17px;
    margin-top: 33px;
    color: var(--gold);
    font-size: 12px;
    font-weight: 700;
  }
  .menu-toggle {
    position: relative;
    z-index: 120;
    border: 1px solid #65716f;
    background: transparent;
    width: 44px;
    height: 42px;
    display: grid;
    place-content: center;
    gap: 6px;
    flex: none;
  }
  .menu-toggle span {
    display: block;
    height: 1px;
    width: 19px;
    background: white;
    transition: transform 0.25s;
  }
  body.menu-open .menu-toggle span:first-child {
    transform: translateY(3.5px) rotate(45deg);
  }
  body.menu-open .menu-toggle span:last-child {
    transform: translateY(-3.5px) rotate(-45deg);
  }
  .nav-overlay {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 99;
    background: rgba(4, 11, 13, 0.72);
    opacity: 0;
    visibility: hidden;
    transition:
      opacity 0.3s,
      visibility 0.3s;
  }
  body.menu-open .nav-overlay {
    opacity: 1;
    visibility: visible;
  }
  .hero {
    min-height: 0;
  }
  .hero__grid {
    min-height: 0;
    padding-top: calc(var(--header-height) + 75px);
    padding-bottom: 105px;
    grid-template-columns: 1fr;
    gap: 55px;
  }
  .hero__copy {
    max-width: 680px;
  }
  .hero h1 {
    white-space: normal;
    font-size: clamp(70px, 9vw, 99px);
  }
  .hero__visual {
    width: min(100%, 540px);
    min-height: 530px;
    height: 550px;
    justify-self: center;
  }
  .portrait__plate {
    left: -12px;
  }
  .profile-grid {
    gap: 55px;
  }
  .profile-art {
    height: 580px;
  }
  .profile-art__label {
    min-width: 270px;
  }
  .contact-grid {
    gap: 50px;
  }
}
@media (max-width: 760px) {
  :root {
    --header-height: 74px;
  }
  html {
    scroll-padding-top: 82px;
  }
  .container {
    width: calc(100% - 44px);
  }
  .topline {
    height: 33px;
    font-size: 8px;
  }
  .topline__aside {
    display: none;
  }
  .site-header {
    top: 33px;
  }
  .header__inner {
    gap: 12px;
  }
  .brand__mark {
    width: 43px;
    height: 43px;
  }
  .brand__mark img {
    width: 40px;
    height: 40px;
  }
  .brand__text strong {
    font-size: 10px;
  }
  .brand__text small {
    font-size: 7px;
  }
  .header-contact {
    display: none;
  }
  .menu-toggle {
    margin-left: auto;
  }
  .hero {
    min-height: 0;
  }
  .hero__grid {
    padding-top: 136px;
    padding-bottom: 101px;
    min-height: unset;
    display: flex;
    flex-direction: column;
    align-items: stretch;
    gap: 55px;
  }
  .hero__copy {
    padding-bottom: 0;
  }
  .hero h1 {
    font-size: clamp(63px, 11vw, 94px);
    white-space: normal;
  }
  .hero__description {
    margin-top: 26px;
    max-width: 560px;
  }
  .hero__footnote {
    margin-top: 34px;
  }
  .hero__visual {
    width: min(520px, 100%);
    min-height: 470px;
    height: 520px;
    align-self: center;
  }
  .portrait__frame {
    width: 87%;
    height: 92%;
  }
  .portrait__vertical {
    right: 4px;
  }
  .portrait__plate {
    left: 0;
    bottom: -21px;
  }
  .hero__scroll {
    bottom: 25px;
    left: 22px;
  }
  .identity-strip__grid {
    grid-template-columns: 1fr;
  }
  .identity-strip__grid > div,
  .identity-strip__grid > div + div {
    padding: 21px 0;
    border-left: 0;
    border-bottom: 1px solid #d4cec4;
  }
  .identity-strip__grid > div:last-child {
    border-bottom: none;
  }
  .section {
    padding-block: 86px;
  }
  h2 {
    font-size: clamp(58px, 9.5vw, 79px);
  }
  .section-heading--two-col {
    grid-template-columns: 1fr;
    gap: 18px;
  }
  .section-heading {
    margin-bottom: 35px;
  }
  .practice-grid {
    grid-template-columns: 1fr;
  }
  .practice-card summary {
    min-height: 106px;
  }
  .quote-band {
    padding-block: 75px;
  }
  .profile-grid {
    grid-template-columns: 1fr;
    gap: 58px;
  }
  .profile-art {
    height: 510px;
    max-width: 540px;
  }
  .profile-content h2 {
    font-size: clamp(61px, 10vw, 84px);
  }
  .timeline__item {
    grid-template-columns: 125px 1fr;
    gap: 20px;
  }
  .timeline__year {
    font-size: 65px;
  }
  .timeline__item h3 {
    font-size: 29px;
  }
  .process-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .process-card {
    max-width: 560px;
  }
  .faq-grid {
    grid-template-columns: 1fr;
    gap: 35px;
  }
  .contact-section {
    padding: 90px 0;
  }
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 46px;
  }
  .contact-copy h2 {
    font-size: clamp(62px, 10vw, 85px);
  }
  .footer-top {
    grid-template-columns: 1fr 1fr;
  }
  .footer-links {
    grid-column: 1 / -1;
    grid-template-columns: repeat(2, 1fr);
  }
  .footer-bottom {
    flex-direction: column;
    gap: 7px;
  }
  .preview-note {
    flex-direction: column;
    gap: 5px;
  }
  .mobile-contact {
    display: block;
    position: fixed;
    z-index: 75;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 11px max(22px, env(safe-area-inset-right))
      calc(11px + env(safe-area-inset-bottom));
    background: rgba(16, 25, 29, 0.96);
    border-top: 1px solid #49504d;
    backdrop-filter: blur(12px);
  }
  .mobile-contact a {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 15px;
    min-height: 48px;
    background: var(--gold);
    color: #1b2528;
    font-size: 11px;
    font-weight: 800;
  }
  .mobile-contact .icon {
    width: 16px;
    height: 16px;
  }
  body {
    padding-bottom: calc(70px + env(safe-area-inset-bottom));
  }
  .toast {
    bottom: calc(90px + env(safe-area-inset-bottom));
    right: 16px;
  }
}
@media (max-width: 450px) {
  .container {
    width: calc(100% - 36px);
  }
  .topline {
    letter-spacing: 0.12em;
  }
  .brand {
    gap: 8px;
  }
  .brand__text strong {
    font-size: 9px;
  }
  .brand__text small {
    font-size: 6.5px;
  }
  .hero__grid {
    padding-top: 126px;
    gap: 46px;
  }
  .hero h1 {
    font-size: clamp(54px, 12vw, 67px);
  }
  .eyebrow {
    font-size: 8.5px;
    letter-spacing: 0.15em;
    gap: 7px;
  }
  .eyebrow__line {
    width: 18px;
  }
  .hero__actions {
    gap: 24px;
  }
  .hero__visual {
    height: 415px;
    min-height: 415px;
  }
  .portrait__frame {
    width: 87%;
  }
  .portrait__plate {
    padding: 14px 15px;
    gap: 10px;
  }
  .portrait__plate strong {
    font-size: 23px;
  }
  .portrait__plate span:not(.portrait__plate-rule) {
    font-size: 8px;
  }
  .portrait__vertical {
    right: -7px;
  }
  h2 {
    font-size: clamp(53px, 13vw, 62px);
  }
  .section {
    padding-block: 75px;
  }
  .section-heading__intro {
    font-size: 13px;
  }
  .practice-card summary {
    grid-template-columns: 30px 1fr 25px;
    padding: 20px 16px;
    gap: 10px;
  }
  .practice-card__number {
    font-size: 25px;
  }
  .practice-card__body strong {
    font-size: 23px;
  }
  .practice-card__body small {
    font-size: 9px;
  }
  .practice-card__detail {
    padding-left: 57px;
    padding-right: 18px;
  }
  .quote-band p {
    font-size: 43px;
  }
  .profile-art {
    height: 410px;
    padding-right: 26px;
  }
  .profile-art__label {
    min-width: 0;
    left: 14px;
    right: 65px;
    padding: 20px;
  }
  .profile-art__label strong {
    font-size: 30px;
  }
  .profile-content h2 {
    font-size: 59px;
  }
  .timeline__item {
    grid-template-columns: 1fr;
    gap: 7px;
    padding: 28px 0;
  }
  .timeline__year {
    font-size: 56px;
  }
  .timeline__item > div {
    padding-right: 25px;
  }
  .timeline__dot {
    top: 33px;
  }
  .contact-card {
    padding: 30px 23px;
  }
  .contact-card h3 {
    font-size: 43px;
  }
  .contact-card__link {
    gap: 10px;
  }
  .contact-card__link-icon {
    width: 32px;
    height: 32px;
  }
  .contact-card__link small {
    font-size: 9px;
  }
  .footer-top {
    grid-template-columns: 1fr;
    gap: 25px;
  }
  .footer-links {
    grid-column: auto;
  }
}
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
  html.has-js [data-reveal] {
    opacity: 1 !important;
    transform: none !important;
  }
}
/* Imagens ausentes no ambiente de demonstração: não exibir ícones de quebra. */
.brand__mark.is-missing img,
.portrait__frame.is-missing img {
  display: none;
}
@media (max-width: 360px) {
  .hero h1 {
    font-size: 42px;
  }
}
```

## File: whatsapp-float.css
```css
/* Advocacia Machado · Contato direto para emergências.
   Carregar depois de style.css. Sem imagens ou bibliotecas adicionais. */

.whatsapp-float {
  --wa-size: 62px;
  --wa-edge: clamp(18px, 2.2vw, 30px);
  --wa-obstacle: 0px;
  --wa-pulse-duration: 3.8s;
  --wa-pulse-scale: 1.2;
  position: fixed;
  z-index: 90;
  right: max(var(--wa-edge), env(safe-area-inset-right, 0px));
  bottom: max(
    calc(var(--wa-obstacle) + var(--wa-edge)),
    calc(env(safe-area-inset-bottom, 0px) + var(--wa-edge))
  );
  width: var(--wa-size);
  height: var(--wa-size);
  isolation: isolate;
  transition:
    opacity 0.2s ease,
    visibility 0.2s ease;
}

/* Terceiro anel: cresce além do halo fixo, sem alterar a área de clique. */
.whatsapp-float::before {
  content: "";
  position: absolute;
  z-index: -1;
  inset: -7px;
  border: 2px solid #1ba55e;
  border-radius: 50%;
  opacity: 0;
  pointer-events: none;
  transform: scale(1);
  animation: whatsapp-emergency-ring var(--wa-pulse-duration) ease-out infinite;
}

@keyframes whatsapp-emergency-ring {
  0% {
    opacity: 0;
    transform: scale(1);
  }

  14% {
    opacity: 0.48;
    transform: scale(1);
  }

  68%,
  100% {
    opacity: 0;
    transform: scale(var(--wa-pulse-scale));
  }
}

/* Durante a leitura e a navegação, o destaque fica nos controles ativos. */
.whatsapp-float.is-message-visible::before,
.whatsapp-float:focus-within::before,
.whatsapp-float.is-suspended::before,
body.menu-open .whatsapp-float::before {
  animation: none;
}

.whatsapp-float__button {
  position: relative;
  display: grid;
  width: 100%;
  height: 100%;
  place-items: center;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 50%;
  background: linear-gradient(145deg, #1ba55e, #0d7840);
  color: #fff;
  box-shadow:
    0 8px 24px rgba(6, 35, 22, 0.25),
    0 0 0 5px rgba(32, 167, 95, 0.12);
  -webkit-tap-highlight-color: transparent;
  touch-action: manipulation;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.whatsapp-float__button:active {
  transform: scale(0.96);
}

.whatsapp-float__button:focus-visible,
.whatsapp-float__copy:focus-visible,
.whatsapp-float__dismiss:focus-visible {
  outline: 3px solid #bea783;
  outline-offset: 5px;
}

.whatsapp-float__icon {
  width: 34px;
  height: 34px;
  fill: currentColor;
}

.whatsapp-float__outline {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: 1.8;
}

.whatsapp-float__message {
  position: absolute;
  top: 50%;
  right: calc(100% + 16px);
  width: 254px;
  max-width: calc(
    100vw - var(--wa-size) - 32px - var(--wa-edge) * 2 -
      env(safe-area-inset-left, 0px) - env(safe-area-inset-right, 0px)
  );
  border: 1px solid #dfd6c6;
  border-radius: 12px;
  background: #faf8f3;
  color: #172126;
  box-shadow: 0 12px 40px rgba(11, 24, 22, 0.18);
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
  transform: translate(8px, -50%);
  transition:
    opacity 0.24s ease,
    transform 0.24s ease,
    visibility 0.24s ease;
}

/* A área transparente mantém o balão aberto ao mover o mouse até ele. */
.whatsapp-float__message::before {
  content: "";
  position: absolute;
  inset: 0 -17px 0 auto;
  width: 17px;
}

.whatsapp-float__message::after {
  content: "";
  position: absolute;
  right: -5px;
  top: calc(50% - 5px);
  width: 10px;
  height: 10px;
  border-top: 1px solid #dfd6c6;
  border-right: 1px solid #dfd6c6;
  background: #faf8f3;
  transform: rotate(45deg);
}

.whatsapp-float.is-message-visible .whatsapp-float__message {
  opacity: 1;
  visibility: visible;
  pointer-events: auto;
  transform: translate(0, -50%);
}

.whatsapp-float__copy {
  display: block;
  padding: 19px 46px 18px 20px;
  border-radius: inherit;
  overflow-wrap: anywhere;
}

.whatsapp-float__eyebrow {
  display: block;
  margin-bottom: 5px;
  color: #806541;
  font-size: 0.5625rem;
  font-weight: 800;
  letter-spacing: 0.1em;
  line-height: 1.6;
  text-transform: uppercase;
}

.whatsapp-float__copy strong {
  display: block;
  font-size: 0.875rem;
  font-weight: 800;
  line-height: 1.5;
}

.whatsapp-float__caption {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 3px;
  color: #52625b;
  font-size: 0.6875rem;
  line-height: 1.7;
}

.whatsapp-float__caption .icon {
  width: 13px;
  height: 13px;
  color: #167447;
}

.whatsapp-float__dismiss {
  position: absolute;
  top: 2px;
  right: 2px;
  display: grid;
  width: 44px;
  height: 44px;
  padding: 0;
  place-items: center;
  border: 0;
  border-radius: 8px;
  background: transparent;
  color: #66736d;
  touch-action: manipulation;
}

.whatsapp-float__dismiss svg {
  width: 16px;
  height: 16px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.6;
  stroke-linecap: round;
}

body.menu-open .whatsapp-float,
.whatsapp-float.is-suspended {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
}

/* Espaço final para o botão não encobrir as últimas linhas do rodapé. */
.site-footer {
  padding-bottom: 110px;
}

@media (hover: hover) and (pointer: fine) {
  .whatsapp-float:hover::before {
    animation: none;
  }

  .whatsapp-float__button:hover {
    transform: translateY(-3px);
    box-shadow:
      0 12px 30px rgba(6, 35, 22, 0.3),
      0 0 0 6px rgba(32, 167, 95, 0.17);
  }

  .whatsapp-float__dismiss:hover {
    background: #eee9df;
    color: #172126;
  }
}

@media (max-width: 760px) {
  .whatsapp-float {
    --wa-size: 56px;
    --wa-edge: 16px;
    --wa-pulse-scale: 1.16;
    /* Fallback sem JS. O script mede a altura real da barra inferior. */
    --wa-obstacle: calc(71px + env(safe-area-inset-bottom, 0px));
  }

  .whatsapp-float__icon {
    width: 31px;
    height: 31px;
  }

  .site-footer {
    padding-bottom: 100px;
  }
}

@media (max-width: 480px) and (min-height: 501px) {
  .whatsapp-float {
    --wa-edge: 14px;
  }

  .whatsapp-float__message {
    top: auto;
    right: 0;
    bottom: calc(100% + 16px);
    width: 254px;
    max-width: calc(
      100vw - var(--wa-edge) * 2 - env(safe-area-inset-left, 0px) -
        env(safe-area-inset-right, 0px)
    );
    transform: translateY(8px);
  }

  .whatsapp-float.is-message-visible .whatsapp-float__message {
    transform: translateY(0);
  }

  .whatsapp-float__message::before {
    inset: auto 0 -17px;
    width: auto;
    height: 17px;
  }

  .whatsapp-float__message::after {
    top: auto;
    right: calc(var(--wa-size) / 2 - 5px);
    bottom: -5px;
    border-top: 0;
    border-bottom: 1px solid #dfd6c6;
  }
}

@media (max-width: 360px) {
  .whatsapp-float {
    --wa-size: 52px;
    --wa-edge: 12px;
    --wa-pulse-scale: 1.12;
  }
}

@media (max-height: 500px) {
  .whatsapp-float {
    --wa-size: 52px;
    --wa-edge: 12px;
    --wa-pulse-scale: 1.12;
  }

  .whatsapp-float__copy {
    padding-block: 12px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .whatsapp-float::before {
    animation: none;
  }

  .whatsapp-float,
  .whatsapp-float__message,
  .whatsapp-float__button {
    transition: none;
  }

  .whatsapp-float__button:hover,
  .whatsapp-float__button:active {
    transform: none;
  }
}

@media print {
  .whatsapp-float {
    display: none;
  }
}
```

## File: whatsapp-float.js
```javascript
/* Advocacia Machado · WhatsApp flutuante, sem dependências.
   O link é direto e funciona mesmo sem JavaScript. */
(() => {
  "use strict";

  const floating = document.querySelector(".whatsapp-float");
  if (!floating) return;

  const message = floating.querySelector(".whatsapp-float__message");
  const mainLink = floating.querySelector(".whatsapp-float__button");
  const dismissButton = floating.querySelector(".whatsapp-float__dismiss");
  const mobileBar = document.querySelector(".mobile-contact");
  const previewToast = document.getElementById("preview-toast");
  const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)");
  const hoverPointer = window.matchMedia("(hover: hover) and (pointer: fine)");
  if (!message || !mainLink || !dismissButton) return;

  /* Tempos em milissegundos. O intervalo conta a partir do balão se fechar. */
  const timing = {
    firstDelay: 4000,
    visibleFor: 6500,
    repeatAfter: 20000,
  };

  let timer;
  let dismissed = false;
  let suspended = false;
  let pointerInside = false;
  let focusInside = false;
  let hasShown = false;

  const clearTimer = () => window.clearTimeout(timer);
  const isHeldOpen = () => pointerInside || focusInside;
  const isBlocked = () =>
    document.hidden ||
    document.body.classList.contains("menu-open") ||
    Boolean(previewToast?.classList.contains("is-open"));

  function setMessageVisible(visible) {
    floating.classList.toggle("is-message-visible", visible);
    message.setAttribute("aria-hidden", String(!visible));
    message.inert = !visible;
    if (visible) hasShown = true;
  }

  function scheduleShow(delay) {
    clearTimer();
    if (dismissed || suspended || reducedMotion.matches || isHeldOpen()) return;
    timer = window.setTimeout(showMessage, delay);
  }

  function scheduleHide() {
    clearTimer();
    if (dismissed || suspended || isHeldOpen()) return;
    timer = window.setTimeout(() => {
      setMessageVisible(false);
      scheduleShow(timing.repeatAfter);
    }, timing.visibleFor);
  }

  function showMessage() {
    clearTimer();
    if (dismissed || suspended || isBlocked()) return;
    setMessageVisible(true);
    if (!isHeldOpen()) scheduleHide();
  }

  function dismissMessage() {
    dismissed = true;
    clearTimer();
    /* Não deixar o foco dentro de um balão que ficou invisível. */
    if (message.contains(document.activeElement)) {
      mainLink.focus({ preventScroll: true });
    }
    setMessageVisible(false);
  }

  function syncAvailability() {
    suspended = isBlocked();
    floating.classList.toggle("is-suspended", suspended);
    floating.inert = suspended;
    if (suspended) floating.setAttribute("aria-hidden", "true");
    else floating.removeAttribute("aria-hidden");
    clearTimer();

    if (suspended) {
      pointerInside = false;
      focusInside = false;
      setMessageVisible(false);
    } else if (!dismissed && isHeldOpen()) {
      showMessage();
    } else {
      setMessageVisible(false);
      scheduleShow(hasShown ? timing.repeatAfter : timing.firstDelay);
    }
  }

  /* A barra pode crescer por zoom, tamanho de fonte ou área segura do aparelho. */
  function updateBottomOffset() {
    const rect = mobileBar?.getBoundingClientRect();
    const occupied =
      rect && rect.width > 0 && rect.height > 0
        ? Math.max(0, window.innerHeight - rect.top)
        : 0;
    floating.style.setProperty("--wa-obstacle", `${Math.ceil(occupied)}px`);
  }

  floating.addEventListener("pointerenter", () => {
    if (!hoverPointer.matches) return;
    pointerInside = true;
    showMessage();
  });

  floating.addEventListener("pointerleave", () => {
    pointerInside = false;
    if (floating.classList.contains("is-message-visible")) scheduleHide();
  });

  floating.addEventListener("focusin", () => {
    focusInside = true;
    showMessage();
  });

  floating.addEventListener("focusout", (event) => {
    if (floating.contains(event.relatedTarget)) return;
    focusInside = false;
    if (floating.classList.contains("is-message-visible")) scheduleHide();
  });

  dismissButton.addEventListener("click", dismissMessage);
  document.addEventListener("keydown", (event) => {
    if (
      event.key === "Escape" &&
      floating.classList.contains("is-message-visible")
    ) {
      dismissMessage();
    }
  });

  /* Não interceptar a navegação: o navegador abre o WhatsApp normalmente. */
  floating.querySelectorAll("a").forEach((link) => {
    link.addEventListener("click", dismissMessage);
  });

  const availabilityObserver = new MutationObserver(syncAvailability);
  availabilityObserver.observe(document.body, {
    attributes: true,
    attributeFilter: ["class"],
  });
  if (previewToast) {
    availabilityObserver.observe(previewToast, {
      attributes: true,
      attributeFilter: ["class"],
    });
  }

  if (mobileBar && "ResizeObserver" in window) {
    const barObserver = new ResizeObserver(updateBottomOffset);
    barObserver.observe(mobileBar);
  }

  window.addEventListener("resize", updateBottomOffset, { passive: true });
  document.addEventListener("visibilitychange", syncAvailability);
  reducedMotion.addEventListener("change", syncAvailability);
  window.addEventListener("pagehide", () => {
    clearTimer();
    setMessageVisible(false);
  });
  window.addEventListener("pageshow", () => {
    updateBottomOffset();
    syncAvailability();
  });

  updateBottomOffset();
  syncAvailability();
})();
```
