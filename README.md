<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Past Tenses – Multiple Choice</title>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #f5f0e8;
    --card: #fffef9;
    --ink: #1c1812;
    --muted: #7a6e5f;
    --rule: #e0d8cc;
    --green: #2d6a4f;
    --green-light: #e8f5ee;
    --green-text: #1b5e35;
    --red: #8b2635;
    --red-light: #f7e8ea;
    --red-text: #7a1e2a;
    --blue: #1d4e89;
    --blue-light: #e8eef7;
    --accent: #b05c2a;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'DM Sans', system-ui, sans-serif;
    background: var(--bg);
    color: var(--ink);
    font-size: 15px;
    line-height: 1.7;
    padding: 2.5rem 1rem 5rem;
  }
  .page { max-width: 680px; margin: 0 auto; }

  header { text-align: center; margin-bottom: 2.5rem; padding-bottom: 1.5rem; border-bottom: 1px solid var(--rule); }
  header h1 { font-family: 'Lora', Georgia, serif; font-size: 2rem; font-weight: 600; letter-spacing: -0.01em; color: var(--ink); margin-bottom: 0.3rem; }
  header p { font-size: 0.9rem; color: var(--muted); font-style: italic; }

  .progress-bar-wrap { background: var(--rule); border-radius: 99px; height: 6px; margin-bottom: 0.5rem; }
  .progress-bar-fill { background: var(--accent); height: 6px; border-radius: 99px; transition: width 0.4s ease; }
  .progress-label { font-size: 12px; color: var(--muted); margin-bottom: 2rem; display: flex; justify-content: space-between; }

  .question-card {
    background: var(--card);
    border: 1px solid var(--rule);
    border-radius: 8px;
    padding: 1.5rem 1.75rem;
    margin-bottom: 1.25rem;
    transition: box-shadow 0.2s;
  }
  .question-card.answered { box-shadow: none; }

  .q-meta { font-size: 11px; font-weight: 500; color: var(--muted); text-transform: uppercase; letter-spacing: 0.07em; margin-bottom: 0.6rem; }
  .q-sentence {
    font-family: 'Lora', Georgia, serif;
    font-size: 1.1rem;
    color: var(--ink);
    margin-bottom: 1.1rem;
    line-height: 1.6;
  }
  .blank { display: inline-block; min-width: 80px; border-bottom: 2px solid var(--accent); color: var(--accent); font-weight: 600; text-align: center; padding: 0 4px; font-style: italic; }

  .options { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 0; }
  .opt {
    font-size: 13px;
    font-family: 'DM Sans', system-ui, sans-serif;
    padding: 6px 16px;
    border-radius: 20px;
    border: 1px solid var(--rule);
    background: var(--bg);
    color: var(--ink);
    cursor: pointer;
    transition: all 0.15s;
    font-weight: 400;
  }
  .opt:hover:not(:disabled) { background: #ede7d9; border-color: #c8bfb0; }
  .opt:disabled { cursor: default; }
  .opt.correct { background: var(--green-light); color: var(--green-text); border-color: var(--green); font-weight: 500; }
  .opt.wrong { background: var(--red-light); color: var(--red-text); border-color: var(--red); }
  .opt.reveal { background: var(--green-light); color: var(--green-text); border-color: var(--green); font-weight: 500; }

  .explanation {
    margin-top: 1rem;
    padding: 0.85rem 1rem;
    border-radius: 5px;
    font-size: 13.5px;
    line-height: 1.65;
    display: none;
  }
  .explanation.show { display: block; }
  .explanation.correct-exp { background: var(--green-light); color: var(--green-text); border-left: 3px solid var(--green); }
  .explanation.wrong-exp { background: var(--red-light); color: var(--red-text); border-left: 3px solid var(--red); }
  .explanation strong { font-weight: 500; }

  .score-summary {
    background: var(--card);
    border: 1px solid var(--rule);
    border-radius: 8px;
    padding: 2rem;
    text-align: center;
    margin-top: 2rem;
    display: none;
  }
  .score-summary.show { display: block; }
  .score-big { font-family: 'Lora', Georgia, serif; font-size: 3.5rem; font-weight: 600; color: var(--accent); line-height: 1; margin-bottom: 0.5rem; }
  .score-msg { font-size: 1rem; color: var(--muted); margin-bottom: 1.5rem; font-style: italic; }
  .restart-btn {
    font-size: 14px; padding: 10px 28px; border-radius: 20px;
    border: 1px solid var(--accent); background: transparent;
    color: var(--accent); cursor: pointer; font-family: 'DM Sans', system-ui, sans-serif;
    transition: all 0.15s;
  }
  .restart-btn:hover { background: var(--accent); color: white; }
</style>
</head>
<body>
<div class="page">
  <header>
    <h1>Past Tenses</h1>
    <p>Scegli la forma corretta per ogni frase &mdash; poi leggi la spiegazione</p>
  </header>

  <div class="progress-bar-wrap"><div class="progress-bar-fill" id="prog-fill" style="width:0%"></div></div>
  <div class="progress-label"><span id="prog-text">0 di 25 completate</span><span id="prog-score">Punteggio: 0</span></div>

  <div id="questions"></div>

  <div class="score-summary" id="summary">
    <div class="score-big" id="final-score"></div>
    <div class="score-msg" id="final-msg"></div>
    <button class="restart-btn" onclick="restart()">Riprova</button>
  </div>
</div>

<script>
const questions = [
  {
    sentence: "I ___ to the cinema yesterday evening.",
    options: ["went", "was going", "had gone"],
    answer: 0,
    correct_exp: "✓ Corretto! <strong>Went</strong> → Past Simple. 'Yesterday evening' indica un momento passato preciso e concluso: il tempo che serve è il Past Simple.",
    wrong_exp: "✗ <em>Yesterday evening</em> è un momento passato definito e chiuso → si usa il <strong>Past Simple</strong> (went). Il Past Continuous 'was going' descriverebbe un'azione in corso, non completata."
  },
  {
    sentence: "While I ___ dinner, the phone rang.",
    options: ["cooked", "was cooking", "had cooked"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Was cooking</strong> → Past Continuous. L'azione di cucinare era in corso quando è arrivata l'interruzione (il telefono ha suonato, al Past Simple).",
    wrong_exp: "✗ L'azione di lunga durata era in corso quando è arrivata l'interruzione → si usa il <strong>Past Continuous</strong> (was cooking). Con <em>while</em> si usa il Past Continuous, l'interruzione breve va al Past Simple."
  },
  {
    sentence: "When we arrived at the cinema, the film ___ already ___.",
    options: ["started", "was starting", "had started"],
    answer: 2,
    correct_exp: "✓ Corretto! <strong>Had started</strong> → Past Perfect. L'inizio del film è avvenuto PRIMA del nostro arrivo: prima di un'altra azione passata si usa il Past Perfect.",
    wrong_exp: "✗ L'azione (l'inizio del film) è avvenuta <strong>prima</strong> di un'altra azione passata (il nostro arrivo) → si usa il <strong>Past Perfect</strong> (had started). È l'equivalente inglese del Trapassato Prossimo: 'era già cominciato'."
  },
  {
    sentence: "He was exhausted because he ___ all night.",
    options: ["worked", "was working", "had been working"],
    answer: 2,
    correct_exp: "✓ Corretto! <strong>Had been working</strong> → Past Perfect Continuous. La stanchezza passata è l'effetto di un'attività durata a lungo PRIMA di quel momento. Enfatizza la durata del processo.",
    wrong_exp: "✗ La stanchezza (effetto) è causata da un'attività durata a lungo prima di quel momento → si usa il <strong>Past Perfect Continuous</strong> (had been working). Serve a spiegare la causa di uno stato passato con enfasi sulla durata."
  },
  {
    sentence: "She ___ her keys yesterday, so she couldn't open the door.",
    options: ["loses", "lost", "had lost"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Lost</strong> → Past Simple. 'Yesterday' è un momento passato definito. Si nota bene: in italiano si direbbe 'ha perso' (passato prossimo), ma in inglese con 'yesterday' serve il Past Simple!",
    wrong_exp: "✗ <em>Yesterday</em> richiede il <strong>Past Simple</strong> (lost), anche se l'italiano userebbe il passato prossimo ('ha perso'). In inglese, con un tempo definito come yesterday, il Present Perfect e il Past Perfect non si possono usare."
  },
  {
    sentence: "What ___ you ___ at 8 o'clock last night?",
    options: ["did you do", "were you doing", "had you done"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Were you doing</strong> → Past Continuous. Si chiede cosa era in corso in un momento preciso del passato ('che facevi alle 8?').",
    wrong_exp: "✗ Per chiedere cosa era <strong>in corso</strong> in un momento preciso del passato si usa il <strong>Past Continuous</strong> (were you doing). 'What did you do?' chiederebbe cosa hai fatto, non cosa stavi facendo in quell'istante."
  },
  {
    sentence: "They ___ TV when the earthquake happened.",
    options: ["watched", "were watching", "had watched"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Were watching</strong> → Past Continuous. L'azione era in corso quando è stata interrotta dall'evento breve (the earthquake happened, al Past Simple).",
    wrong_exp: "✗ L'azione era in corso quando è stata interrotta da un evento breve → <strong>Past Continuous</strong> (were watching). Struttura classica: azione lunga al Past Continuous + interruzione al Past Simple, unite da <em>when</em>."
  },
  {
    sentence: "I didn't hear the doorbell because I ___ a shower.",
    options: ["had", "was having", "had had"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Was having</strong> → Past Continuous. L'azione era in corso nello stesso momento in cui ha suonato il campanello. Nota: 'have a shower' si può usare al Continuous perché è un'azione.",
    wrong_exp: "✗ L'azione (fare la doccia) era in corso nello stesso momento del campanello → <strong>Past Continuous</strong> (was having). Qui 'have' è azionale ('have a shower' = fare la doccia), quindi si può usare al Continuous."
  },
  {
    sentence: "The bus ___ when we got to the stop, so we took a taxi.",
    options: ["left", "was leaving", "had left"],
    answer: 2,
    correct_exp: "✓ Corretto! <strong>Had left</strong> → Past Perfect. Il bus è partito PRIMA del nostro arrivo alla fermata. L'ordine degli eventi è chiaro solo con il Past Perfect.",
    wrong_exp: "✗ Il bus è partito <strong>prima</strong> del nostro arrivo → <strong>Past Perfect</strong> (had left). In italiano: 'il bus era già partito'. Se si usasse il Past Simple, sembrerebbe che i due eventi siano simultanei."
  },
  {
    sentence: "She ___ snow before she moved to Italy.",
    options: ["never saw", "had never seen", "was never seeing"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Had never seen</strong> → Past Perfect. Con <em>before</em>, l'esperienza mancata è avvenuta prima del momento passato (il trasloco). In italiano: 'non aveva mai visto'.",
    wrong_exp: "✗ Prima del trasloco (momento passato) non c'era mai stata quell'esperienza → <strong>Past Perfect</strong> (had never seen). Con <em>before/after</em> e due momenti passati, il più antico va al Past Perfect."
  },
  {
    sentence: "Columbus ___ America in 1492.",
    options: ["discovered", "was discovering", "had discovered"],
    answer: 0,
    correct_exp: "✓ Corretto! <strong>Discovered</strong> → Past Simple. Un evento storico concluso con una data precisa ('in 1492') si esprime sempre con il Past Simple.",
    wrong_exp: "✗ Un evento storico con data precisa si esprime con il <strong>Past Simple</strong> (discovered). Il Past Continuous indicherebbe un'azione in corso; il Past Perfect serve solo per un'azione anteriore a un'altra azione passata."
  },
  {
    sentence: "While my mum ___, my dad was reading the newspaper.",
    options: ["cooked", "was cooking", "had cooked"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Was cooking</strong> → Past Continuous. Due azioni in corso allo stesso tempo nel passato: entrambe al Past Continuous, spesso unite da <em>while</em>.",
    wrong_exp: "✗ Due azioni parallele in corso allo stesso momento → entrambe al <strong>Past Continuous</strong> (was cooking... was reading). <em>While</em> (mentre) introduce l'azione di sfondo in corso."
  },
  {
    sentence: "I ___ Marco at the supermarket last Saturday.",
    options: ["saw", "was seeing", "had seen"],
    answer: 0,
    correct_exp: "✓ Corretto! <strong>Saw</strong> → Past Simple. Un incontro è un'azione breve e conclusa ('incontrai/ho incontrato'), con un momento definito ('last Saturday').",
    wrong_exp: "✗ Un'azione breve e conclusa con un tempo definito ('last Saturday') → <strong>Past Simple</strong> (saw). Attenzione: <em>see</em> nel senso di 'incontrare/vedere' non si usa al Continuous."
  },
  {
    sentence: "They ___ for two hours when the train finally arrived.",
    options: ["waited", "were waiting", "had been waiting"],
    answer: 2,
    correct_exp: "✓ Corretto! <strong>Had been waiting</strong> → Past Perfect Continuous. L'attesa era iniziata PRIMA dell'arrivo del treno ed era durata due ore: azione precedente + enfasi sulla durata.",
    wrong_exp: "✗ L'attesa durava <strong>da due ore prima</strong> che il treno arrivasse → <strong>Past Perfect Continuous</strong> (had been waiting). Combina il Trapassato ('aspettavano da due ore') con l'enfasi sulla durata del processo."
  },
  {
    sentence: "He said he ___ his wallet.",
    options: ["lost", "had lost", "was losing"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Had lost</strong> → Past Perfect nel discorso indiretto. Il Passato Prossimo italiano ('ha detto che aveva perso') diventa Past Perfect in inglese indiretto.",
    wrong_exp: "✗ Nel <strong>discorso indiretto</strong>, il Passato Prossimo italiano diventa Past Perfect: 'he said he had lost'. La perdita è avvenuta prima del momento in cui ha parlato."
  },
  {
    sentence: "When I was a child, I ___ to school by bus every day.",
    options: ["went", "was going", "had gone"],
    answer: 0,
    correct_exp: "✓ Corretto! <strong>Went</strong> → Past Simple per un'abitudine passata ('every day'). In italiano si usa l'imperfetto ('andavo'), in inglese basta il Past Simple.",
    wrong_exp: "✗ Le abitudini passate si esprimono con il <strong>Past Simple</strong> (went). L'italiano usa l'imperfetto ('andavo'), ma in inglese il Continuous indicherebbe un'azione in corso, non un'abitudine ripetuta."
  },
  {
    sentence: "The ground was wet because it ___.",
    options: ["rained", "was raining", "had been raining"],
    answer: 2,
    correct_exp: "✓ Corretto! <strong>Had been raining</strong> → Past Perfect Continuous. Il terreno bagnato (effetto) è la conseguenza della pioggia (causa) avvenuta prima. Enfasi sul processo, non sul risultato.",
    wrong_exp: "✗ L'effetto (terreno bagnato) ha una causa precedente → <strong>Past Perfect Continuous</strong> (had been raining). 'It had rained' (Past Perfect) porrebbe l'attenzione sul risultato; con il Continuous si enfatizza il processo durato nel tempo."
  },
  {
    sentence: "I ___ answer your call because I was driving.",
    options: ["didn't", "wasn't", "hadn't"],
    answer: 0,
    correct_exp: "✓ Corretto! <strong>Didn't</strong> → negativo del Past Simple. Per negare un verbo al passato si usa <em>didn't + verbo base</em> (didn't answer), mai 'wasn't/weren't' da soli.",
    wrong_exp: "✗ Per negare un'azione al passato si usa <strong>didn't + verbo base</strong> (didn't answer). <em>Wasn't</em> si usa solo con <em>be</em> o con il Past Continuous: 'I wasn't driving' è corretto, ma 'I wasn't answer' no."
  },
  {
    sentence: "By the time we got to the party, everyone ___ home.",
    options: ["went", "was going", "had gone"],
    answer: 2,
    correct_exp: "✓ Corretto! <strong>Had gone</strong> → Past Perfect. <em>By the time</em> ('entro il momento in cui') introduce un limite temporale: quello che era già successo prima va al Past Perfect.",
    wrong_exp: "✗ Con <em>by the time</em> ('entro il momento in cui') l'azione era già conclusa prima del nostro arrivo → <strong>Past Perfect</strong> (had gone). In italiano: 'tutti erano già andati a casa'."
  },
  {
    sentence: "She ___ for her exam the whole evening, so I didn't disturb her.",
    options: ["studied", "was studying", "had studied"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Was studying</strong> → Past Continuous. L'attività era in corso per tutta la sera ('the whole evening'): un'azione di lunga durata in sfondo, non un'azione puntuale conclusa.",
    wrong_exp: "✗ 'The whole evening' descrive un'attività in corso nel periodo passato → <strong>Past Continuous</strong> (was studying). Enfatizza lo svolgersi continuato dell'azione, non il suo completamento."
  },
  {
    sentence: "I ___ that book three times when I was at university.",
    options: ["read", "was reading", "had read"],
    answer: 0,
    correct_exp: "✓ Corretto! <strong>Read</strong> → Past Simple. 'When I was at university' è un periodo chiuso e finito: si contano le letture completate in quel periodo. (Pronuncia: /red/ come 'red'!)",
    wrong_exp: "✗ 'When I was at university' è un periodo <strong>concluso</strong> → si conta il numero di volte con il <strong>Past Simple</strong> (read, pronunciato /red/). Il Continuous non conta azioni completate; il Past Perfect servirebbe solo per un'azione prima di un'altra."
  },
  {
    sentence: "___ you ___ your homework before dinner?",
    options: ["Did you finish", "Were you finishing", "Had you finished"],
    answer: 2,
    correct_exp: "✓ Corretto! <strong>Had you finished</strong> → Past Perfect. La domanda chiede se i compiti erano completati PRIMA di un momento passato (la cena). In italiano: 'avevi finito'.",
    wrong_exp: "✗ La domanda riguarda il completamento <strong>prima</strong> di un momento passato (la cena) → <strong>Past Perfect</strong> (Had you finished). 'Did you finish' chiederebbe se hai finito, senza il confronto con la cena."
  },
  {
    sentence: "He ___ in that factory for twenty years before he retired.",
    options: ["works", "had worked", "was working"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Had worked</strong> → Past Perfect con <em>before</em>. La situazione durata vent'anni è avvenuta interamente prima del pensionamento (altro momento passato).",
    wrong_exp: "✗ La situazione durata vent'anni si è conclusa <strong>prima</strong> del pensionamento → <strong>Past Perfect</strong> (had worked). Non è 'has worked' (Present Perfect): la situazione NON continua nel presente, si è chiusa con il ritiro."
  },
  {
    sentence: "I was reading in bed when the lights ___ out.",
    options: ["were going", "went", "had gone"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Went</strong> → Past Simple. L'interruzione breve ('la luce andò via') interrompe l'azione di sfondo ('I was reading', al Past Continuous).",
    wrong_exp: "✗ L'interruzione breve va al <strong>Past Simple</strong> (went), mentre l'azione di sfondo in corso sta al Past Continuous ('I was reading'). Struttura classica: Past Continuous + when + Past Simple."
  },
  {
    sentence: "What ___ you ___ yesterday evening? Nothing special.",
    options: ["were you doing", "did you do", "had you done"],
    answer: 1,
    correct_exp: "✓ Corretto! <strong>Did you do</strong> → Past Simple. Qui si chiede cosa hai fatto (azioni compiute), non cosa era in corso: la risposta 'Nothing special' conferma che si parla di attività concluse.",
    wrong_exp: "✗ Se si chiede cosa <strong>hai fatto</strong> (azioni compiute in un periodo definito come 'yesterday evening') si usa il <strong>Past Simple</strong> (did you do). 'Were you doing' chiederebbe cosa stavi facendo in un istante preciso."
  }
];

let score = 0;
let answered = 0;
const total = questions.length;

function buildQuestions() {
  const container = document.getElementById('questions');
  container.innerHTML = '';
  questions.forEach((q, i) => {
    const card = document.createElement('div');
    card.className = 'question-card';
    card.id = 'q' + i;

    const meta = document.createElement('div');
    meta.className = 'q-meta';
    meta.textContent = 'Domanda ' + (i + 1) + ' di ' + total;

    const sentence = document.createElement('div');
    sentence.className = 'q-sentence';
    sentence.innerHTML = q.sentence.split('___').join('<span class="blank">___</span>');

    const opts = document.createElement('div');
    opts.className = 'options';
    const exp = document.createElement('div');
    exp.className = 'explanation';
    q.options.forEach((opt, j) => {
      const btn = document.createElement('button');
      btn.className = 'opt';
      btn.textContent = opt;
      btn.onclick = () => checkAnswer(i, j, btn, opts, exp);
      opts.appendChild(btn);
    });

    card.appendChild(meta);
    card.appendChild(sentence);
    card.appendChild(opts);
    card.appendChild(exp);
    container.appendChild(card);
  });
  updateProgress();
}

function checkAnswer(qi, chosen, btn, opts, exp) {
  const q = questions[qi];
  const allBtns = opts.querySelectorAll('.opt');
  allBtns.forEach(b => b.disabled = true);

  const isCorrect = chosen === q.answer;
  if (isCorrect) {
    btn.classList.add('correct');
    score++;
    exp.className = 'explanation show correct-exp';
    exp.innerHTML = q.correct_exp;
  } else {
    btn.classList.add('wrong');
    allBtns[q.answer].classList.add('reveal');
    exp.className = 'explanation show wrong-exp';
    exp.innerHTML = q.wrong_exp;
  }

  answered++;
  updateProgress();

  if (answered === total) {
    setTimeout(showSummary, 600);
  }
}

function updateProgress() {
  const pct = (answered / total) * 100;
  document.getElementById('prog-fill').style.width = pct + '%';
  document.getElementById('prog-text').textContent = answered + ' di ' + total + ' completate';
  document.getElementById('prog-score').textContent = 'Punteggio: ' + score;
}

function showSummary() {
  const summary = document.getElementById('summary');
  summary.classList.add('show');
  document.getElementById('final-score').textContent = score + ' / ' + total;
  let msg = '';
  const pct = score / total;
  if (pct >= 0.9) msg = 'Eccellente! La tua padronanza dei tempi passati è ottima.';
  else if (pct >= 0.7) msg = 'Molto bene! Rileggi le spiegazioni degli errori per migliorare ancora.';
  else if (pct >= 0.5) msg = 'Buon lavoro. Ripassa le regole e riprova — ci sei quasi!';
  else msg = 'Continua a studiare! Rileggi le spiegazioni con attenzione e riprova.';
  document.getElementById('final-msg').textContent = msg;
  summary.scrollIntoView({ behavior: 'smooth', block: 'start' });
}

function restart() {
  score = 0;
  answered = 0;
  document.getElementById('summary').classList.remove('show');
  buildQuestions();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

buildQuestions();
</script>
</body>
</html>
