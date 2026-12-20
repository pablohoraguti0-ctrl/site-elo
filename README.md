[index.html](https://github.com/user-attachments/files/36622674/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Relações com Investidores | Elo</title>
<meta name="theme-color" content="#003933">
<meta name="description" content="Projeto conceitual da página de Relações com Investidores da Elo.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{
  --mata:#003933;--mar:#3AD566;--areia:#FBFAF6;--ink:#000;--ceu:#4D80FF;--sol:#FFD033;--tarde:#E7422D;
  --soft:#F0EEE4;--line:#DAD8CC;--muted:#4B5F5B;
  --font:"DM Sans","Segoe UI",Roboto,Helvetica,Arial,sans-serif;
}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth;scroll-padding-top:84px}
body{font-family:var(--font);color:var(--ink);background:var(--areia);line-height:1.55;font-size:17px}
a{color:inherit}
:focus-visible{outline:3px solid var(--ceu);outline-offset:3px}
.skip{position:absolute;left:12px;top:-60px;background:var(--sol);padding:10px 16px;border-radius:999px;z-index:20;font-weight:500}
.skip:focus{top:12px}
.wrap{max-width:1160px;margin:0 auto;padding:0 24px}
.notice{background:var(--sol);font-size:14px;padding:8px 0}

header{position:sticky;top:0;z-index:10;background:var(--areia);border-bottom:1px solid var(--line)}
.bar{display:flex;align-items:center;gap:32px;height:68px}
.logo{font-weight:700;font-size:28px;letter-spacing:-.03em;text-decoration:none;color:var(--mata)}
.logo small{font-weight:500;font-size:15px;color:var(--muted);margin-left:10px;letter-spacing:0}
nav{display:flex;gap:22px;margin-left:auto;font-size:15px;overflow-x:auto}
nav a{text-decoration:none;white-space:nowrap;padding:4px 0;border-bottom:3px solid transparent}
nav a:hover{border-color:var(--mar)}
.back{font-size:14px;font-weight:500;border:1.5px solid var(--mata);color:var(--mata);border-radius:999px;padding:7px 16px;text-decoration:none;white-space:nowrap}
.back:hover{background:var(--mata);color:var(--areia)}

.btn{display:inline-block;font:inherit;font-weight:500;font-size:16px;padding:13px 26px;border-radius:999px;border:1.5px solid var(--mata);background:var(--mata);color:var(--areia);text-decoration:none;cursor:pointer;transition:background .15s,color .15s,border-color .15s}
.btn:hover{background:var(--mar);border-color:var(--mar);color:var(--mata)}
.btn.alt{background:transparent;color:inherit;border-color:currentColor}
.btn.alt:hover{background:var(--mata);border-color:var(--mata);color:var(--areia)}

.hero{background:var(--mata);color:var(--areia);padding:88px 0 80px}
.hero .wrap{display:grid;grid-template-columns:1.5fr 1fr;gap:56px;align-items:end}
.hero h1{font-size:clamp(42px,6.4vw,84px);line-height:1;letter-spacing:-.035em;font-weight:700;margin-bottom:24px}
.hero p{font-size:20px;max-width:34em;color:#cfdcd8;margin-bottom:32px}
.hero .actions{display:flex;gap:14px;flex-wrap:wrap}
.hero .btn{background:var(--mar);border-color:var(--mar);color:var(--mata)}
.hero .btn:hover{background:var(--sol);border-color:var(--sol)}
.hero .btn.alt{background:transparent;color:var(--areia);border-color:var(--areia)}
.hero .btn.alt:hover{background:var(--areia);color:var(--mata)}
.next{background:var(--sol);color:var(--ink);border-radius:28px;padding:30px}
.next h2{font-size:16px;font-weight:500;margin-bottom:10px}
.next .date{font-size:clamp(44px,5vw,60px);font-weight:700;letter-spacing:-.035em;line-height:1}
.next p{font-size:16px;color:#332b00;margin:10px 0 0}
.next .last{border-top:1.5px solid rgba(0,0,0,.25);margin-top:22px;padding-top:14px;font-size:15px;display:flex;justify-content:space-between;gap:12px}
.next a{font-weight:500}

section{padding:84px 0}
section.soft{background:var(--soft)}
.head{max-width:44em;margin-bottom:40px}
.head h2{font-size:clamp(30px,4vw,46px);line-height:1.08;letter-spacing:-.03em;margin-bottom:12px;color:var(--mata)}
.head p{color:var(--muted);font-size:19px}

.nums{display:grid;grid-template-columns:repeat(4,1fr);border-top:3px solid var(--mata)}
.num{padding:24px 20px 8px 0}
.num strong{display:block;font-size:clamp(34px,4.4vw,56px);letter-spacing:-.035em;line-height:1.05;color:var(--mata)}
.num span{color:var(--muted);font-size:15px}
.hint{font-size:14px;color:var(--muted);margin-top:18px}

.tabs{display:flex;gap:8px;margin-bottom:28px}
.tab{font:inherit;font-weight:500;padding:10px 22px;border-radius:999px;border:1.5px solid var(--mata);background:transparent;color:var(--mata);cursor:pointer}
.tab:hover{background:var(--mar);border-color:var(--mar)}
.tab[aria-selected="true"]{background:var(--mata);color:var(--areia)}
.panel{display:none;grid-template-columns:repeat(3,1fr);gap:20px}
.panel.on{display:grid}
.quarter{border:1px solid var(--line);background:var(--areia);border-radius:20px;padding:24px}
.quarter h3{font-size:30px;letter-spacing:-.025em;margin-bottom:14px;color:var(--mata)}
.quarter ul{list-style:none;padding:0}
.quarter li{border-top:1px solid var(--line)}
.quarter li a{display:flex;justify-content:space-between;gap:12px;padding:11px 0;text-decoration:none;font-size:16px}
.quarter li a:hover{text-decoration:underline;text-decoration-color:var(--mar);text-decoration-thickness:3px}
.quarter li a i{font-style:normal;color:var(--muted);font-size:14px}

.cal{list-style:none;padding:0;border-top:3px solid var(--mata)}
.cal li{display:grid;grid-template-columns:150px 1fr auto;gap:24px;align-items:center;padding:20px 0;border-bottom:1px solid var(--line)}
.cal time{font-weight:700;font-size:24px;letter-spacing:-.025em;color:var(--mata)}
.cal b{display:block;font-weight:500}
.cal small{color:var(--muted);font-size:15px}
.tbc::before{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--tarde);margin-right:7px}
.cal a{font-size:15px;font-weight:500;color:var(--mata)}

.two{display:grid;grid-template-columns:1fr 1fr;gap:56px}
.owners{display:grid;gap:12px;margin-top:8px}
.owner{border:1px solid var(--line);border-radius:16px;padding:18px 22px;display:flex;justify-content:space-between;align-items:center;background:var(--areia)}
.owner span{color:var(--muted);font-size:15px}
.links{list-style:none;padding:0;border-top:3px solid var(--mata)}
.links li{border-bottom:1px solid var(--line)}
.links a{display:block;padding:15px 0;text-decoration:none;font-weight:500}
.links a:hover{text-decoration:underline;text-decoration-color:var(--mar);text-decoration-thickness:3px}

.chips{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:20px}
.chip{font:inherit;font-size:15px;padding:8px 18px;border-radius:999px;border:1.5px solid var(--line);background:var(--areia);cursor:pointer}
.chip:hover{border-color:var(--mata)}
.chip[aria-pressed="true"]{background:var(--mata);color:var(--areia);border-color:var(--mata)}
.docs{list-style:none;padding:0;border-top:3px solid var(--mata)}
.docs li{display:grid;grid-template-columns:1fr auto auto;gap:20px;align-items:center;padding:16px 0;border-bottom:1px solid var(--line)}
.docs li[hidden]{display:none}
.docs a{text-decoration:none;font-weight:500}
.docs a:hover{text-decoration:underline;text-decoration-color:var(--mar);text-decoration-thickness:3px}
.docs small{color:var(--muted)}

.esg{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.esg>div{background:var(--areia);border-radius:20px;padding:28px}
.esg h3{font-size:22px;letter-spacing:-.02em;margin-bottom:8px;color:var(--mata)}
.esg p{color:var(--muted);font-size:16px;margin-bottom:14px}
.esg a{font-weight:500;color:var(--mata)}

details{border-top:1px solid var(--line);padding:20px 0}
details:last-of-type{border-bottom:1px solid var(--line)}
summary{cursor:pointer;font-weight:500;font-size:19px;list-style:none;display:flex;justify-content:space-between;gap:20px}
summary::-webkit-details-marker{display:none}
summary::after{content:"+";font-size:26px;line-height:1;color:var(--mata)}
details[open] summary::after{content:"−"}
details p{color:var(--muted);margin-top:12px;max-width:46em}

.alert{background:var(--mar);color:var(--mata)}
.alert .head h2,.alert .head p{color:var(--mata)}
.sub{display:flex;gap:12px;flex-wrap:wrap;max-width:560px}
.sub input{flex:1;min-width:220px;font:inherit;padding:13px 20px;border-radius:999px;border:1.5px solid var(--mata);background:var(--areia);color:var(--ink)}
.sub input::placeholder{color:var(--muted)}
.alert .btn:hover{background:var(--ink);border-color:var(--ink);color:var(--areia)}
#msg{margin-top:14px;min-height:1.5em;font-weight:500}
.contact{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.contact div{border-top:3px solid var(--mata);padding-top:16px}
.contact h3{font-size:19px;margin-bottom:6px;color:var(--mata)}
.contact p{color:var(--muted);font-size:16px}

footer{background:var(--ink);color:var(--areia);padding:64px 0 32px;font-size:15px}
.cols{display:grid;grid-template-columns:repeat(4,1fr);gap:32px}
footer h4{font-size:16px;margin-bottom:14px}
footer ul{list-style:none;padding:0}
footer li{margin-bottom:9px}
footer a{color:#d8d6cc;text-decoration:none}
footer a:hover{color:var(--mar);text-decoration:underline}
.legal{margin-top:48px;padding-top:20px;border-top:1px solid #333;color:#a8a8a0}

@media (max-width:860px){
  html{scroll-padding-top:124px}
  .hero .wrap,.two{grid-template-columns:1fr}
  .nums{grid-template-columns:1fr 1fr}
  .panel.on,.esg,.contact{grid-template-columns:1fr}
  .cols{grid-template-columns:1fr 1fr}
  .cal li{grid-template-columns:1fr;gap:6px}
  .docs li{grid-template-columns:1fr auto}
  .docs li small{display:none}
  .bar{flex-wrap:wrap;height:auto;gap:6px 16px;padding-top:12px;justify-content:space-between}
  .logo small{display:none}
  nav{order:3;width:100%;margin-left:0;padding-bottom:10px}
  section{padding:60px 0}
}
.hero{position:relative;overflow:hidden}
.hero::before{content:"elo";content:"elo"/"";position:absolute;right:-30px;bottom:-150px;font-weight:700;font-size:520px;letter-spacing:-.06em;line-height:1;color:var(--mar);opacity:.07;pointer-events:none}
.hero .wrap{position:relative}
.stripe{height:8px;background:linear-gradient(90deg,var(--tarde),var(--sol),var(--mar),var(--ceu))}
.side{position:relative}
.cardart{display:block;width:250px;margin:0 8px -64px auto;transform:rotate(-8deg);position:relative;filter:drop-shadow(0 14px 18px rgba(0,0,0,.25))}
.next{position:relative}
.disc{width:112px;height:112px;border-radius:50%;overflow:hidden;margin-bottom:20px}
.disc svg,.disc img{display:block;width:100%;height:100%;object-fit:cover}
.alert .wrap{display:grid;grid-template-columns:1fr auto;gap:56px;align-items:center}
.alert .disc{width:200px;height:200px;margin:0}
@media (max-width:860px){.cardart{width:190px;margin-bottom:-48px}.alert .wrap{grid-template-columns:1fr}.alert .disc{display:none}}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}.btn{transition:none}}
</style>
</head>
<body>
<a class="skip" href="#topo">Ir para o conteúdo</a>

<div class="notice"><div class="wrap">Projeto conceitual. A Elo é uma empresa de capital fechado e os dados abaixo são ilustrativos, para serem substituídos por informações oficiais.</div></div>

<header>
  <div class="wrap bar">
    <a class="logo" href="#topo">elo<small>Relações com Investidores</small></a>
    <nav aria-label="Seções">
      <a href="#visao-geral">Visão geral</a>
      <a href="#resultados">Resultados</a>
      <a href="#calendario">Calendário</a>
      <a href="#governanca">Governança</a>
      <a href="#publicacoes">Publicações</a>
      <a href="#esg">Sustentabilidade</a>
      <a href="#contato">Contato</a>
    </nav>
    <a class="back" href="https://www.elo.com.br/">Voltar ao site da Elo</a>
  </div>
</header>

<main id="topo">

<div class="hero">
  <div class="wrap">
    <div>
      <h1>Mais clareza sobre a Elo.</h1>
      <p>Resultados, calendário e documentos em um só lugar, com linguagem direta e arquivos prontos para baixar.</p>
      <div class="actions">
        <a class="btn" href="#resultados">Ver resultados</a>
        <a class="btn alt" href="#alertas">Receber alertas por e-mail</a>
      </div>
    </div>
    <div class="side">
      <svg class="cardart" viewBox="0 0 300 190" aria-hidden="true"><rect width="300" height="190" rx="22" fill="#3AD566"/><path d="M252 0V190" stroke="#FBFAF6" stroke-width="4"/><rect x="34" y="70" width="46" height="36" rx="7" fill="#FFD033"/><path d="M34 88H80M57 70V106" stroke="#003933" stroke-opacity=".35" stroke-width="2"/><path d="M98 80q10 10 0 20M108 74q16 16 0 32" fill="none" stroke="#003933" stroke-width="3" stroke-linecap="round"/><text x="34" y="160" font-family="DM Sans,Arial,sans-serif" font-weight="700" font-size="34" fill="#003933">elo</text></svg>
      <aside class="next" aria-label="Próximo evento">
      <h2>Próxima divulgação de resultados</h2>
      <div class="date">Fev 2027</div>
      <p>Resultados do 4º trimestre e do ano de 2026. Data a confirmar.</p>
      <div class="last"><span>Último release: 3T26</span><a href="#resultados">Baixar</a></div>
      <p><a href="#calendario">Ver calendário completo</a></p>
    </aside>
    </div>
  </div>
</div>

<div class="stripe" aria-hidden="true"></div>

<section id="visao-geral">
  <div class="wrap">
    <div class="head">
      <h2>A Elo em números</h2>
      <p>Os principais indicadores do último período divulgado, sempre com a data de referência ao lado.</p>
    </div>
    <div class="nums">
      <div class="num"><strong>XX bi</strong><span>Transações no ano</span></div>
      <div class="num"><strong>XX mi</strong><span>Cartões ativos</span></div>
      <div class="num"><strong>R$ XX bi</strong><span>Volume financeiro</span></div>
      <div class="num"><strong>XX%</strong><span>Crescimento sobre o ano anterior</span></div>
    </div>
    <p class="hint">Valores ilustrativos. Referência: 3T26.</p>
  </div>
</section>

<section id="resultados" class="soft">
  <div class="wrap">
    <div class="head">
      <h2>Central de resultados</h2>
      <p>Escolha o ano e baixe o release, as demonstrações financeiras, a apresentação e a planilha de cada trimestre.</p>
    </div>
    <div class="tabs" role="tablist" aria-label="Ano dos resultados">
      <button class="tab" role="tab" id="t2026" aria-controls="y2026" tabindex="0" aria-selected="true" data-y="2026">2026</button>
      <button class="tab" role="tab" id="t2025" aria-controls="y2025" tabindex="-1" aria-selected="false" data-y="2025">2025</button>
      <button class="tab" role="tab" id="t2024" aria-controls="y2024" tabindex="-1" aria-selected="false" data-y="2024">2024</button>
    </div>

    <div class="panel on" id="y2026" role="tabpanel" aria-labelledby="t2026">
      <article class="quarter"><h3>3T26</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
      <article class="quarter"><h3>2T26</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
      <article class="quarter"><h3>1T26</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
    </div>
    <div class="panel" id="y2025" role="tabpanel" aria-labelledby="t2025">
      <article class="quarter"><h3>4T25</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
      <article class="quarter"><h3>3T25</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
      <article class="quarter"><h3>2T25</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
    </div>
    <div class="panel" id="y2024" role="tabpanel" aria-labelledby="t2024">
      <article class="quarter"><h3>4T24</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
      <article class="quarter"><h3>3T24</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
      <article class="quarter"><h3>2T24</h3><ul>
        <li><a href="#">Release de resultados <i>PDF</i></a></li>
        <li><a href="#">Demonstrações financeiras <i>PDF</i></a></li>
        <li><a href="#">Apresentação <i>PDF</i></a></li>
        <li><a href="#">Planilha de indicadores <i>XLSX</i></a></li></ul></article>
    </div>
  </div>
</section>

<section id="calendario">
  <div class="wrap">
    <div class="head">
      <h2>Calendário de eventos</h2>
      <p>Datas de divulgação, assembleias e reuniões com investidores. Adicione ao seu calendário para não perder nenhuma.</p>
    </div>
    <ul class="cal">
      <li><time>Fev 2027</time><div><b>Divulgação dos resultados do 4T26</b><small class="tbc">Data a confirmar</small></div><a href="#">Adicionar ao calendário</a></li>
      <li><time>Mar 2027</time><div><b>Assembleia Geral Ordinária</b><small class="tbc">Data a confirmar</small></div><a href="#">Adicionar ao calendário</a></li>
      <li><time>Mai 2027</time><div><b>Divulgação dos resultados do 1T27</b><small class="tbc">Data a confirmar</small></div><a href="#">Adicionar ao calendário</a></li>
    </ul>
  </div>
</section>

<section id="governanca" class="soft">
  <div class="wrap two">
    <div>
      <div class="head">
        <h2>Governança e acionistas</h2>
        <p>A Elo Serviços S.A. é uma empresa de capital fechado. Conheça quem a controla e como ela é administrada.</p>
      </div>
      <div class="owners">
        <div class="owner"><b>Bradesco</b><span>Participação a informar</span></div>
        <div class="owner"><b>Banco do Brasil</b><span>Participação a informar</span></div>
        <div class="owner"><b>Caixa</b><span>Participação a informar</span></div>
      </div>
    </div>
    <div>
      <ul class="links" style="margin-top:8px">
        <li><a href="#">Estatuto social</a></li>
        <li><a href="#">Conselho de Administração e Diretoria</a></li>
        <li><a href="#">Comitês</a></li>
        <li><a href="#">Código de Ética e Conduta</a></li>
        <li><a href="#">Políticas corporativas</a></li>
        <li><a href="#">Canal confidencial</a></li>
      </ul>
    </div>
  </div>
</section>

<section id="publicacoes">
  <div class="wrap">
    <div class="head">
      <h2>Publicações e documentos</h2>
      <p>Filtre por tipo e baixe o que precisar.</p>
    </div>
    <div class="chips" role="group" aria-label="Filtrar documentos">
      <button class="chip" aria-pressed="true" data-c="all">Todos</button>
      <button class="chip" aria-pressed="false" data-c="res">Resultados</button>
      <button class="chip" aria-pressed="false" data-c="gov">Governança</button>
      <button class="chip" aria-pressed="false" data-c="com">Comunicados</button>
    </div>
    <p class="hint" id="count" role="status" style="margin:0 0 12px">5 documentos</p>
    <ul class="docs">
      <li data-c="res"><a href="#">Release de resultados 3T26</a><small>Resultados</small><small>PDF</small></li>
      <li data-c="com"><a href="#">Comunicado ao mercado</a><small>Comunicados</small><small>PDF</small></li>
      <li data-c="gov"><a href="#">Estatuto social atualizado</a><small>Governança</small><small>PDF</small></li>
      <li data-c="gov"><a href="#">Política de gestão de riscos</a><small>Governança</small><small>PDF</small></li>
      <li data-c="res"><a href="#">Demonstrações financeiras anuais 2025</a><small>Resultados</small><small>PDF</small></li>
    </ul>
  </div>
</section>

<section id="esg" class="soft">
  <div class="wrap">
    <div class="head">
      <h2>Sustentabilidade</h2>
      <p>Como a Elo cuida do ambiente, das pessoas e da forma de fazer negócio.</p>
    </div>
    <div class="esg">
      <div><div class="disc" aria-hidden="true"><svg viewBox="0 0 120 120"><circle cx="60" cy="60" r="60" fill="#3AD566"/><path d="M60 88C38 80 34 56 44 38c14 2 36 8 40 28 2 12-10 22-24 22z" fill="#003933"/><path d="M60 88L56 56" stroke="#3AD566" stroke-width="3" stroke-linecap="round"/></svg></div><h3>Ambiental</h3><p>Metas, indicadores e iniciativas para reduzir o impacto da operação.</p><a href="#">Ver relatório</a></div>
      <div><div class="disc" aria-hidden="true"><svg viewBox="0 0 120 120"><circle cx="60" cy="60" r="60" fill="#FFD033"/><g fill="#003933"><circle cx="48" cy="50" r="9"/><circle cx="74" cy="54" r="8"/><path d="M32 88c0-14 7-22 16-22s16 8 16 22z"/><path d="M60 88c0-11 6-18 14-18s14 7 14 18z"/></g></svg></div><h3>Social</h3><p>Inclusão financeira, diversidade e programas de impacto nas comunidades.</p><a href="#">Ver relatório</a></div>
      <div><div class="disc" aria-hidden="true"><svg viewBox="0 0 120 120"><circle cx="60" cy="60" r="60" fill="#4D80FF"/><path d="M60 32l26 10v20c0 16-12 26-26 32-14-6-26-16-26-32V42z" fill="#003933"/><path d="M48 62l9 9 17-18" fill="none" stroke="#4D80FF" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/></svg></div><h3>Governança</h3><p>Ética, privacidade e segurança dos dados em todas as áreas.</p><a href="#">Ver relatório</a></div>
    </div>
  </div>
</section>

<section id="faq">
  <div class="wrap">
    <div class="head"><h2>Perguntas frequentes</h2></div>
    <details><summary>A Elo tem ações na bolsa?</summary><p>Não. A Elo é uma empresa de capital fechado, controlada por Bradesco, Banco do Brasil e Caixa. Esta página reúne as informações que ela divulga a acionistas, parceiros e ao mercado.</p></details>
    <details><summary>Onde encontro os resultados mais recentes?</summary><p>Na central de resultados, organizada por ano e trimestre, com release, demonstrações financeiras, apresentação e planilha.</p></details>
    <details><summary>Como recebo os comunicados?</summary><p>Cadastre seu e-mail em “Receber alertas”. Você escolhe se quer só resultados ou todos os comunicados.</p></details>
    <details><summary>Com quem falo sobre uma dúvida de investidor?</summary><p>Pelo e-mail da área de Relações com Investidores, na seção de contato.</p></details>
  </div>
</section>

<section id="alertas" class="alert">
  <div class="wrap">
    <div>
    <div class="head">
      <h2>Receba os resultados no seu e-mail</h2>
      <p>Avisamos quando houver novo release, comunicado ou evento no calendário.</p>
    </div>
    <form class="sub" id="f">
      <input type="email" id="email" placeholder="seu@email.com" aria-label="Seu e-mail" required>
      <button class="btn" type="submit">Cadastrar e-mail</button>
    </form>
    <p id="msg" role="status"></p>
    </div>
    <div class="disc" aria-hidden="true"><svg viewBox="0 0 200 200"><circle cx="100" cy="100" r="100" fill="#003933"/><rect x="50" y="64" width="100" height="72" rx="10" fill="none" stroke="#FBFAF6" stroke-width="6"/><path d="M54 72l46 36 46-36" fill="none" stroke="#3AD566" stroke-width="6" stroke-linejoin="round"/></svg></div>
  </div>
</section>

<section id="contato">
  <div class="wrap">
    <div class="head"><h2>Fale com Relações com Investidores</h2></div>
    <div class="contact">
      <div><h3>E-mail</h3><p>ri@exemplo.com.br</p></div>
      <div><h3>Telefone</h3><p>(11) 0000-0000</p></div>
      <div><h3>Imprensa</h3><p>Para pedidos de jornalistas, use a página de imprensa da Elo.</p></div>
    </div>
  </div>
</section>

</main>

<footer>
  <div class="wrap">
    <div class="cols">
      <div><h4>Sobre a Elo</h4><ul><li><a href="#">Institucional</a></li><li><a href="#">Trabalhe conosco</a></li><li><a href="#">Imprensa</a></li><li><a href="#">Inovação</a></li></ul></div>
      <div><h4>Investidores</h4><ul><li><a href="#resultados">Resultados</a></li><li><a href="#calendario">Calendário</a></li><li><a href="#governanca">Governança</a></li><li><a href="#publicacoes">Publicações</a></li></ul></div>
      <div><h4>Transparência</h4><ul><li><a href="#">Política de privacidade</a></li><li><a href="#">Participantes do arranjo</a></li><li><a href="#">Ética e conduta</a></li></ul></div>
      <div><h4>Serviços</h4><ul><li><a href="#">Consultoria</a></li><li><a href="#">Dev.Elo</a></li><li><a href="#">Central de ajuda</a></li></ul></div>
    </div>
    <p class="legal">©2026 Elo Serviços S.A. Projeto conceitual com dados ilustrativos.</p>
  </div>
</footer>

<script>
// Abas de ano (setas esquerda/direita navegam entre os anos)
var tabs=[].slice.call(document.querySelectorAll('.tab'));
function sel(t){tabs.forEach(function(b){var on=b===t;b.setAttribute('aria-selected',on);b.tabIndex=on?0:-1;document.getElementById('y'+b.dataset.y).classList.toggle('on',on)})}
tabs.forEach(function(t,i){
  t.addEventListener('click',function(){sel(t)});
  t.addEventListener('keydown',function(e){
    var n=e.key==='ArrowRight'?i+1:e.key==='ArrowLeft'?i-1:null;
    if(n===null)return;
    e.preventDefault();
    var x=tabs[(n+tabs.length)%tabs.length];sel(x);x.focus();
  });
});
// Filtro de documentos
document.querySelectorAll('.chip').forEach(function(c){
  c.addEventListener('click',function(){
    document.querySelectorAll('.chip').forEach(function(b){b.setAttribute('aria-pressed','false')});
    c.setAttribute('aria-pressed','true');
    var n=0;
    document.querySelectorAll('.docs li').forEach(function(li){
      li.hidden = c.dataset.c!=='all' && li.dataset.c!==c.dataset.c;
      if(!li.hidden)n++;
    });
    document.getElementById('count').textContent=n+(n===1?' documento':' documentos');
  });
});
// Cadastro de alertas (demonstração, sem envio real)
document.getElementById('f').addEventListener('submit',function(e){
  e.preventDefault();
  document.getElementById('msg').textContent='E-mail cadastrado: '+document.getElementById('email').value+'. Você vai receber os próximos comunicados.';
  this.reset();
});
</script>
</body>
</html>
