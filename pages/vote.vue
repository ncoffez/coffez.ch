<!--
  ============================================================
  VOTE — « Wer ist wer in Schaffhausen » 2026 (Schaffhauser Nachrichten)
  Route : /vote   ·   Page temporaire (vote ouvert jusqu'au 20.12.2026)
  1) Le portrait paru dans le magazine (texte original DE + traductions FR/EN)
  2) Le mode d'emploi du vote, pour les lecteurs qui ne lisent pas l'allemand.
  Coupures SN reproduites avec l'autorisation de la rédaction (cf. /presse).
  ============================================================
-->
<template>
  <div class="vote-root">

<header class="vote-top">
  <a href="/riviera" class="vote-logo">Coffez<span>.ch</span></a>
  <div class="vote-lang" role="tablist" aria-label="Sprache / Langue / Language">
    <button v-for="l in ['de','fr','en']" :key="l" type="button" role="tab"
            :aria-selected="lang === l" :class="{ active: lang === l }" @click="lang = l">{{ l.toUpperCase() }}</button>
  </div>
</header>

<main class="vote-wrap">

  <!-- 1. Couverture + titre -->
  <section class="hero">
    <a :href="SITE" target="_blank" rel="noopener" class="hero-cover">
      <img src="/wer-ist-wer/couverture-sn.jpg" :alt="c.coverAlt" loading="eager" decoding="async">
    </a>
    <div class="hero-txt">
      <p class="art-src">{{ c.source }}</p>
      <h1 class="hero-h1">{{ c.h1 }}</h1>
      <a :href="SITE" target="_blank" rel="noopener" class="hero-link">{{ c.siteLink }}</a>
    </div>
  </section>

  <!-- 2. Le vote -->
  <section class="vote-sec">
    <h2 class="vote-h2">{{ c.voteTitle }}</h2>
    <p class="vote-deadline">{{ c.deadline }}</p>
    <ol class="vote-steps">
      <li>
        <p>{{ c.s1 }}</p>
        <a :href="FICHE" target="_blank" rel="noopener" class="vote-cta">{{ c.s1btn }}</a>
      </li>
      <li>
        <p>{{ c.s2 }}</p>
        <span class="vote-btn">👑 Setze Deinem Favoriten ein Krönchen auf!</span>
        <p class="vote-trad">{{ c.s2t }}</p>
      </li>
      <li>
        <p>{{ c.s3 }}</p>
      </li>
    </ol>
    <p class="vote-thanks">{{ c.thanks }}</p>
  </section>

  <!-- 3. Le portrait tel qu'il est publié -->
  <article class="art">
    <p class="art-src">{{ c.artSrc }}</p>
    <img class="art-img" src="/wer-ist-wer/portrait-sn.jpg" :alt="c.photoAlt" loading="lazy" decoding="async">
    <h2 class="art-name">Pascal Coffez</h2>
    <p class="art-role">{{ c.role }}</p>
    <p class="art-body">{{ c.body }}</p>
    <p class="art-q">{{ c.qTitle }}</p>
    <p class="art-a">{{ c.qAnswer }}</p>
    <a :href="FICHE" target="_blank" rel="noopener" class="hero-link">{{ c.readOnline }}</a>
  </article>

  <!-- 4. Presse -->
  <section class="press">
    <h2 class="press-h">{{ c.pressTitle }}</h2>
    <a :href="EDITO" target="_blank" rel="noopener" class="press-fig">
      <img src="/wer-ist-wer/editorial-robin-blanck.jpg" :alt="c.pressAlt" loading="lazy" decoding="async">
    </a>
    <p class="press-cap">{{ c.pressCap }}</p>
    <a :href="EDITO" target="_blank" rel="noopener" class="hero-link">{{ c.pressRead }}</a>
  </section>

</main>

  </div>
</template>

<script setup>
definePageMeta({ layout: false })

const FICHE = 'https://weristwer.shn.ch/seite-3/269'
const SITE = 'https://weristwer.shn.ch/'
const EDITO = 'https://www.shn.ch/forum-meinung/meinung/2026-11-21/neue-ausgabe-des-wer-ist-wer-aber-wer-sind-wir-eigentlich'

const lang = ref('de')

const TXT = {
  de: {
    source: 'Schaffhauser Nachrichten · «Wer ist wer in Schaffhausen» · November 2026 · Kultur',
    coverAlt: 'Titelseite Schaffhauser Magazin November 2026: Wer ist wer in Schaffhausen',
    h1: 'Wer ist wer in Schaffhausen 2026',
    siteLink: 'Alle Porträts online ansehen →',
    artSrc: 'Mein Porträt, Seite 55 · Kultur',
    readOnline: 'Porträt auf shn.ch lesen →',
    photoAlt: 'Pascal Coffez, Porträt im «Wer ist wer in Schaffhausen» 2026',
    pressTitle: 'Presse',
    pressCap: 'Editorial von Robin Blanck, Chefredaktor «Schaffhauser Nachrichten» · Schaffhauser Magazin, November 2026, Seite 5',
    pressAlt: 'Editorial «Schaffhauser Magazin», Seite 5, von Robin Blanck',
    pressRead: 'Editorial online lesen →',
    role: 'Pressezeichner, Porträtist und Maler unter dem Pseudonym Don S. *1957 in Sainghin-en-Weppes / Frankreich',
    body: 'Nach seinem Kommunikationsstudium war Pascal Coffez in Paris Chefredaktor der beiden Magazine «Entreprise CNP» und «Diapason» von CNP Assurances. Das Unternehmen war damals Frankreichs grösster Lebensversicherer mit 14 Millionen Kundinnen und Kunden. Heute arbeitet er in der Schweiz als Porträtist an Veranstaltungen wie Firmenempfängen, Fachmessen und Hochzeiten. Seine Rubrik «Mon Dieu» erscheint seit 2017 in den «Schaffhauser Nachrichten». Pascal Coffez lebt seit Anfang 2026 in Montreux.',
    qTitle: 'Das fehlt in Schaffhausen noch',
    qAnswer: 'Ein Autobahnschild: «Schaffhausen–Saunapolis, nächste Ausfahrt».',
    voteTitle: 'Abstimmen in 3 Schritten',
    deadline: 'Kostenlos · bis Sonntag, 20. Dezember 2026',
    s1: 'Mein Porträt auf shn.ch öffnen.',
    s1btn: 'Zum Porträt →',
    s2: 'Aufs Krönchen klicken:',
    s2t: 'Noch kein Konto? «Jetzt kostenlos registrieren» – E-Mail und Passwort genügen.',
    s3: 'Nach der Anmeldung nochmals aufs Krönchen klicken. Fertig!',
    thanks: 'Herzlichen Dank. — Pascal',
  },
  fr: {
    source: 'Schaffhauser Nachrichten · « Wer ist wer in Schaffhausen » · novembre 2026 · Culture',
    coverAlt: 'Couverture du Schaffhauser Magazin de novembre 2026 : Wer ist wer in Schaffhausen',
    h1: 'Wer ist wer in Schaffhausen 2026',
    siteLink: 'Voir tous les portraits en ligne →',
    artSrc: 'Mon portrait, page 55 · Culture',
    readOnline: 'Lire le portrait sur shn.ch →',
    photoAlt: 'Pascal Coffez, portrait dans le « Wer ist wer in Schaffhausen » 2026',
    pressTitle: 'Presse',
    pressCap: 'Éditorial de Robin Blanck, rédacteur en chef des « Schaffhauser Nachrichten » · Schaffhauser Magazin, novembre 2026, page 5',
    pressAlt: 'Éditorial du Schaffhauser Magazin, page 5, par Robin Blanck',
    pressRead: 'Lire l’éditorial en ligne →',
    role: 'Dessinateur de presse, portraitiste et peintre sous le pseudonyme Don S. Né en 1957 à Sainghin-en-Weppes (France)',
    body: 'Après des études de communication, Pascal Coffez a été à Paris rédacteur en chef des deux magazines « Entreprise CNP » et « Diapason » de CNP Assurances, alors premier assureur-vie de France avec 14 millions de clients. Aujourd’hui, il travaille en Suisse comme portraitiste lors d’événements tels que réceptions d’entreprise, salons professionnels et mariages. Sa rubrique « Mon Dieu » paraît depuis 2017 dans les « Schaffhauser Nachrichten ». Pascal Coffez vit à Montreux depuis début 2026.',
    qTitle: 'Ce qui manque encore à Schaffhouse',
    qAnswer: 'Un panneau d’autoroute : « Schaffhausen–Saunapolis, prochaine sortie ».',
    voteTitle: 'Voter en 3 étapes',
    deadline: 'Gratuit · jusqu’au dimanche 20 décembre 2026',
    s1: 'Ouvrez ma fiche sur le site des SN.',
    s1btn: 'Ouvrir ma fiche →',
    s2: 'Cliquez sur la couronne :',
    s2t: 'Pas encore de compte ? « Jetzt kostenlos registrieren » (s’inscrire gratuitement) : un e-mail et un mot de passe suffisent.',
    s3: 'Une fois inscrit, cliquez à nouveau sur la couronne. C’est fait !',
    thanks: 'Merci de tout cœur. — Pascal',
  },
  en: {
    source: 'Schaffhauser Nachrichten · “Wer ist wer in Schaffhausen” · November 2026 · Culture',
    coverAlt: 'Cover of the Schaffhauser Magazin, November 2026: Wer ist wer in Schaffhausen',
    h1: 'Wer ist wer in Schaffhausen 2026',
    siteLink: 'See all portraits online →',
    artSrc: 'My portrait, page 55 · Culture',
    readOnline: 'Read the portrait on shn.ch →',
    photoAlt: 'Pascal Coffez, portrait in “Wer ist wer in Schaffhausen” 2026',
    pressTitle: 'Press',
    pressCap: 'Editorial by Robin Blanck, editor-in-chief of the “Schaffhauser Nachrichten” · Schaffhauser Magazin, November 2026, page 5',
    pressAlt: 'Editorial in the Schaffhauser Magazin, page 5, by Robin Blanck',
    pressRead: 'Read the editorial online →',
    role: 'Press cartoonist, portrait artist and painter under the pseudonym Don S. Born 1957 in Sainghin-en-Weppes (France)',
    body: 'After studying communication, Pascal Coffez was editor-in-chief in Paris of the two magazines “Entreprise CNP” and “Diapason” published by CNP Assurances, then France’s largest life insurer with 14 million customers. Today he works in Switzerland as a portrait artist at events such as corporate receptions, trade fairs and weddings. His column “Mon Dieu” has appeared in the Schaffhauser Nachrichten since 2017. Pascal Coffez has lived in Montreux since early 2026.',
    qTitle: 'What Schaffhausen is still missing',
    qAnswer: 'A motorway sign: “Schaffhausen–Saunapolis, next exit”.',
    voteTitle: 'Vote in 3 steps',
    deadline: 'Free · until Sunday, 20 December 2026',
    s1: 'Open my profile on the SN website.',
    s1btn: 'Open my profile →',
    s2: 'Click the crown:',
    s2t: 'No account yet? “Jetzt kostenlos registrieren” (register for free): an email and a password are enough.',
    s3: 'Once registered, click the crown again. Done!',
    thanks: 'Thank you so much. — Pascal',
  },
}

const c = computed(() => TXT[lang.value])

useHead({
  title: 'Pascal Coffez · «Wer ist wer in Schaffhausen» 2026 · Coffez',
  meta: [
    { name: 'description', content: 'Porträt von Pascal Coffez im «Wer ist wer in Schaffhausen» 2026 der Schaffhauser Nachrichten, mit Anleitung zum Publikumsvoting (DE/FR/EN).' }
  ],
  link: [
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700;800&family=Inter:wght@400;500;600;700&family=Source+Serif+4:wght@400;600&display=swap' }
  ]
})
</script>

<style>
.vote-root {
  --teal:#1ABFBF; --teal-dark:#001e2b; --sky:#E0F5FA; --gold:#9C7E4E;
  --text:#0F1923; --muted:#6B7280; --border:#E5E7EB; --grey-cool:#F4F6F8;
  font-family:'Inter',sans-serif;color:var(--text);background:#fff;min-height:100vh;-webkit-font-smoothing:antialiased;
}
.vote-root .vote-top{position:sticky;top:0;z-index:10;background:rgba(255,255,255,0.95);backdrop-filter:blur(12px);
  border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;padding:12px 20px;}
.vote-root .vote-logo{font-family:'Sora',sans-serif;font-weight:800;font-size:19px;color:var(--text);text-decoration:none;letter-spacing:-0.02em;}
.vote-root .vote-logo span{color:var(--teal);}
.vote-root .vote-lang{display:flex;gap:6px;}
.vote-root .vote-lang button{font-family:'Sora',sans-serif;font-size:14px;font-weight:700;letter-spacing:0.06em;
  background:var(--grey-cool);border:none;border-radius:100px;padding:9px 15px;cursor:pointer;color:var(--muted);}
.vote-root .vote-lang button.active{background:var(--teal);color:#fff;}

.vote-root .vote-wrap{max-width:660px;margin:0 auto;padding:40px 22px 80px;}

/* Article */
.vote-root .art-src{font-size:13px;font-weight:600;color:var(--gold);margin:0 0 12px;line-height:1.5;}
.vote-root .art-name{font-family:'Sora',sans-serif;font-size:clamp(34px,7vw,46px);font-weight:800;letter-spacing:-0.03em;line-height:1.05;margin:0 0 10px;}
.vote-root .art-role{font-size:16px;line-height:1.5;color:var(--muted);margin:0 0 22px;}
.vote-root .art-img{width:100%;height:auto;display:block;border-radius:14px;margin:0 0 24px;}
.vote-root .art-body{font-family:'Source Serif 4',Georgia,serif;font-size:20px;line-height:1.7;margin:0 0 24px;}
.vote-root .art-a{margin-bottom:22px !important;}
.vote-root .art-q{font-size:15px;font-weight:700;color:var(--gold);margin:0 0 4px;}
.vote-root .art-a{font-family:'Source Serif 4',Georgia,serif;font-size:20px;line-height:1.6;margin:0;}

/* Hero */
.vote-root .hero{display:flex;gap:22px;align-items:center;margin:0 0 8px;}
.vote-root .hero-cover{flex:0 0 38%;max-width:230px;}
.vote-root .hero-cover img{width:100%;height:auto;display:block;border-radius:6px;box-shadow:0 6px 24px rgba(0,0,0,.18);}
.vote-root .hero-h1{font-family:'Sora',sans-serif;font-size:clamp(24px,5.5vw,34px);font-weight:800;letter-spacing:-0.02em;line-height:1.1;margin:0 0 14px;}
.vote-root .hero-link{display:inline-block;color:var(--gold);font-weight:700;font-size:16px;text-decoration:none;border-bottom:1.5px solid var(--gold);}
.vote-root .art{margin-top:48px;}
/* Presse */
.vote-root .press{margin-top:48px;padding-top:32px;border-top:1px solid #E2E8EC;}
.vote-root .press-h{font-family:'Sora',sans-serif;font-size:22px;font-weight:800;margin:0 0 16px;}
.vote-root .press-fig{display:block;}
.vote-root .press-fig img{width:100%;height:auto;display:block;border:1px solid #E2E8EC;border-radius:6px;box-shadow:0 4px 18px rgba(0,0,0,.10);}
.vote-root .press-cap{font-size:14px;color:#5B6770;margin:12px 0 14px;line-height:1.5;}
/* Vote */
.vote-root .vote-sec{margin-top:28px;padding:32px 24px;background:var(--grey-cool);border-radius:20px;}
.vote-root .vote-h2{font-family:'Sora',sans-serif;font-size:28px;font-weight:800;letter-spacing:-0.02em;margin:0 0 6px;}
.vote-root .vote-deadline{font-size:16px;color:var(--muted);margin:0 0 28px;}
.vote-root .vote-steps{list-style:none;counter-reset:step;padding:0;margin:0;}
.vote-root .vote-steps li{counter-increment:step;position:relative;padding:0 0 24px 52px;}
.vote-root .vote-steps li::before{content:counter(step);position:absolute;left:0;top:-3px;width:36px;height:36px;border-radius:50%;
  background:var(--teal);color:#fff;font-family:'Sora',sans-serif;font-weight:800;font-size:17px;
  display:flex;align-items:center;justify-content:center;}
.vote-root .vote-steps p{font-size:18px;line-height:1.55;margin:0 0 10px;}
.vote-root .vote-cta{display:inline-block;background:var(--teal);color:#fff;border-radius:100px;padding:14px 26px;
  font-family:'Sora',sans-serif;font-weight:700;font-size:16px;text-decoration:none;}
.vote-root .vote-btn{display:inline-block;background:#fff;border:2px solid var(--text);border-radius:10px;padding:9px 14px;font-weight:700;font-size:15px;margin:0 0 8px;}
.vote-root .vote-trad{font-size:15px !important;color:var(--muted);}
.vote-root .vote-thanks{font-family:'Sora',sans-serif;font-size:18px;font-weight:700;margin:8px 0 0;}
</style>
