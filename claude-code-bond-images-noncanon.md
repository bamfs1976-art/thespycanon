# Claude Code — James Bond 007: Image Fixes + Non-Canon Section

## File
`james-bond-007.html` — single-file HTML app, ~3,864 lines. All CSS, JS, and data inline. Vanilla JS only. No build system.

---

## Part 1 — Fix broken image wiki titles

The `wikiImg()` function fetches from `https://en.wikipedia.org/api/rest_v1/page/summary/{title}` and retrieves the thumbnail. Several `wiki:` values in the data arrays are wrong — they either point to fictional character pages (which have no thumbnail), use spaces instead of underscores, use incorrect article titles, or encode characters incorrectly.

Make the following targeted changes. **Only change the `wiki:` value on each entry. Do not alter any other field.**

---

### 1.1 — CHARACTERS array fixes

Find each entry by its `label` field and update the `wiki:` value to the corrected title below.

| Label | Current wiki value | Correct wiki value |
|---|---|---|
| `"M — Robert Brown"` | `"Robert_Brown_(British_actor)"` | `"Robert_Brown_(actor)"` |
| `"Moneypenny — Caroline Bliss"` | `"Caroline_Bliss"` | `"Caroline_Bliss_(actress)"` |
| `"Moneypenny — Samantha Bond"` | `"Samantha_Bond"` | `"Samantha_Bond_(actress)"` |
| `"Bill Tanner — Chief of Staff"` | `"Bill_Tanner_(James_Bond)"` | `"Rory_Kinnear"` |
| `"Felix Leiter — CIA"` | `"Felix_Leiter"` | `"Jack_Lord"` |
| `"Tiger Tanaka — Japanese SIS"` | `"Tiger_Tanaka"` | `"Tetsurō_Tamba"` |
| `"Valentin Zukovsky — KGB/Russian Mafia"` | `"Valentin_Dmitrovich_Zukovsky"` | `"Robbie_Coltrane"` |
| `"General Gogol — KGB"` | `"General_Gogol"` | `"Walter_Gotell"` |
| `"Vesper Lynd"` | `"Vesper_Lynd"` | `"Eva_Green"` |
| `"Anya Amasova — Agent XXX"` | `"Anya_Amasova"` | `"Barbara_Bach"` |
| `"Nomi — Agent 007"` | `"Lashana_Lynch"` | `"Lashana_Lynch"` *(keep — already correct)* |
| `"Madeleine Swann"` | `"Madeleine_Swann"` | `"Léa_Seydoux"` |
| `"Paloma — CIA"` | `"Paloma_(No_Time_to_Die)"` | `"Ana_de_Armas"` |

For the `"Léa_Seydoux"` wiki title, the function uses `encodeURIComponent()` so the accented character is fine as-is in the data — write it as the plain string `"Léa_Seydoux"` in the JS data.

---

### 1.2 — BOND_GIRLS array fixes

Find each entry by its `a` (actor) field and update `wiki:` as follows.

| Actor `a` field | Current wiki value | Correct wiki value |
|---|---|---|
| `"Jane Seymour"` | `"Jane Seymour (actress)"` | `"Jane_Seymour_(actress)"` |
| `"Maryam d'Abo"` | `"Maryam_d%27Abo"` | `"Maryam_d'Abo"` |
| `"Bérénice Marlohe"` | `"Berenice Marlohe"` | `"Bérénice_Marlohe"` |

> Note: The `wikiImg` function already calls `encodeURIComponent()` on the title before fetching, so do **not** pre-encode the values yourself. Write the natural Unicode string. The function handles encoding.

---

### 1.3 — CREATIVES / Directors array fixes

Find each entry by its `name` field and update `wiki:` as follows.

| Name | Current wiki value | Correct wiki value |
|---|---|---|
| `"Terence Young"` | `"Terence_Young_(director)"` | `"Terence_Young"` |
| `"Guy Hamilton"` | `"Guy_Hamilton_(director)"` | `"Guy_Hamilton"` |
| `"Lewis Gilbert"` | `"Lewis_Gilbert_(director)"` | `"Lewis_Gilbert"` |
| `"Peter R. Hunt"` | `"Peter_R._Hunt"` | `"Peter_Hunt_(director)"` |
| `"John Glen"` | `"John_Glen_(director)"` | `"John_Glen"` |
| `"Martin Campbell"` | `"Martin_Campbell_(director)"` | `"Martin_Campbell"` |
| `"Roger Spottiswoode"` | `"Roger_Spottiswoode"` | `"Roger_Spottiswoode"` *(keep — check if page exists, if not use `"Spottiswoode_and_Duval"` — but likely correct)* |
| `"Lee Tamahori"` | `"Lee_Tamahori"` | `"Lee_Tamahori"` *(keep)* |
| `"Cary Joji Fukunaga"` | `"Cary_Joji_Fukunaga"` | `"Cary_Joji_Fukunaga"` *(keep)* |

---

### 1.4 — CREATIVES / Composers array fixes

| Name | Current wiki value | Correct wiki value |
|---|---|---|
| `"George Martin"` | `"George_Martin"` | `"George_Martin"` *(keep — correct page exists with thumbnail)* |
| `"Éric Serra"` | `"Éric_Serra"` | `"Éric_Serra"` *(keep — natural Unicode, encodeURIComponent handles it)* |

---

### 1.5 — CREATIVES / Producers and crew fixes

| Name | Current wiki value | Correct wiki value |
|---|---|---|
| `"Ken Adam"` | `"Ken_Adam_(production_designer)"` | `"Ken_Adam"` |
| `"Peter Lamont"` | `"Peter_Lamont_(production_designer)"` | `"Peter_Lamont"` |

---

### 1.6 — FILMS array fixes

The film poster images use a separate `img:` field (direct Wikipedia file redirect URLs), not the `wikiImg()` API. Check each film entry's `img:` URL. If the URL uses a filename that no longer matches the current Wikipedia file, replace it with the correct one.

**Films to fix — replace the `img:` URL with the correct Wikipedia redirect:**

| Film | Replace `img:` with |
|---|---|
| `"A View to a Kill"` | `"https://en.wikipedia.org/wiki/Special:Redirect/file/A_View_to_a_Kill_film_poster.jpg"` |
| `"The Living Daylights"` | `"https://en.wikipedia.org/wiki/Special:Redirect/file/The_Living_Daylights_film_poster.jpg"` |
| `"Licence to Kill"` | `"https://en.wikipedia.org/wiki/Special:Redirect/file/Licence_to_kill_poster.jpg"` |
| `"No Time to Die"` | `"https://en.wikipedia.org/wiki/Special:Redirect/file/No_Time_to_Die_(poster).jpg"` |

For all other films whose `img:` URLs already load correctly, leave them unchanged.

---

## Part 2 — Add non-canon Bond section

### 2.1 — Add nav links

In the desktop `<ul class="nav-links">`, add after the existing `<li><a href="#books">Books</a></li>`:
```html
<li><a href="#noncanon">Non-Canon</a></li>
```

In the mobile drawer, in the "Films & Cast" section, add:
```html
<a href="#noncanon">Non-Canon</a>
```

---

### 2.2 — Add HTML section

Insert this new section in the HTML **after** `<section id="books">` and before `<section id="actors">`:

```html
<section id="noncanon" aria-labelledby="sh-noncanon">
  <div class="sh">
    <span class="sh-label">Outside the EON Canon · 1954 – 1983</span>
    <h2 class="sh-title" id="sh-noncanon">Beyond the <em>Official Films</em></h2>
    <div class="sh-rule"></div>
  </div>
  <div class="nc-tabs">
    <button type="button" class="nc-tab active" onclick="switchNcTab(event,'nc-films')">Films &amp; TV</button>
    <button type="button" class="nc-tab" onclick="switchNcTab(event,'nc-books')">Books &amp; Comics</button>
    <button type="button" class="nc-tab" onclick="switchNcTab(event,'nc-context')">Rights &amp; History</button>
  </div>
  <div id="nc-films" class="nc-panel nc-active"></div>
  <div id="nc-books" class="nc-panel" style="display:none"></div>
  <div id="nc-context" class="nc-panel" style="display:none"></div>
</section>
```

---

### 2.3 — Add CSS

Add this block to the `<style>` section, immediately before the closing `</style>` tag (or grouped with other section CSS):

```css
/* ═══ NON-CANON ═══ */
#noncanon{background:var(--dark)}
.nc-tabs{display:flex;gap:4px;justify-content:center;margin-bottom:44px;flex-wrap:wrap}
.nc-tab{font-family:'Oswald',sans-serif;font-size:12px;font-weight:400;letter-spacing:2px;text-transform:uppercase;background:transparent;border:1px solid rgba(201,168,76,.35);color:rgba(245,240,232,.6);padding:9px 26px;cursor:pointer;transition:all .3s}
.nc-tab.active{background:var(--gold);border-color:var(--gold);color:#000;font-weight:600}
.nc-tab:hover:not(.active){border-color:var(--gold);color:var(--gold)}
.nc-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(340px,1fr));gap:28px;max-width:1300px;margin:0 auto}
.nc-card{background:var(--dark2);border:1px solid rgba(201,168,76,.15);overflow:hidden;transition:all .3s}
.nc-card:hover{border-color:var(--gold);transform:translateY(-4px)}
.nc-card-banner{height:8px;background:linear-gradient(90deg,var(--gold),rgba(201,168,76,.3))}
.nc-card-banner.spoof{background:linear-gradient(90deg,#7a3a8a,rgba(122,58,138,.3))}
.nc-card-banner.tv{background:linear-gradient(90deg,#2a6a8a,rgba(42,106,138,.3))}
.nc-card-banner.book{background:linear-gradient(90deg,#3a7a3a,rgba(58,122,58,.3))}
.nc-card-banner.comic{background:linear-gradient(90deg,#8a4a1a,rgba(138,74,26,.3))}
.nc-body{padding:22px 24px 26px}
.nc-tag{font-family:'Oswald',sans-serif;font-size:10px;font-weight:400;letter-spacing:2.5px;text-transform:uppercase;margin-bottom:8px}
.nc-tag.film{color:#c9a84c}
.nc-tag.spoof{color:#b060c8}
.nc-tag.tv{color:#60a0c8}
.nc-tag.book{color:#70b870}
.nc-tag.comic{color:#c8804a}
.nc-title{font-family:'Playfair Display',serif;font-size:21px;font-weight:700;color:var(--white);margin-bottom:4px;line-height:1.2}
.nc-meta{font-family:'Oswald',sans-serif;font-size:11px;font-weight:400;letter-spacing:1px;color:rgba(201,168,76,.7);margin-bottom:14px}
.nc-desc{font-family:'Cormorant Garamond',serif;font-size:14px;color:var(--text);line-height:1.7;margin-bottom:14px}
.nc-fact{font-family:'Cormorant Garamond',serif;font-size:13px;font-style:italic;color:rgba(201,168,76,.65);border-left:2px solid rgba(201,168,76,.3);padding-left:12px;margin-top:12px;line-height:1.6}
.nc-cast{display:flex;flex-wrap:wrap;gap:6px;margin-top:12px}
.nc-cast-pill{font-family:'Oswald',sans-serif;font-size:10px;letter-spacing:.5px;color:rgba(201,168,76,.8);background:rgba(201,168,76,.07);border:1px solid rgba(201,168,76,.18);padding:3px 9px}
.nc-context-wrap{max-width:900px;margin:0 auto}
.nc-context-block{background:var(--dark2);border:1px solid rgba(201,168,76,.12);padding:28px 32px;margin-bottom:22px}
.nc-context-title{font-family:'Playfair Display',serif;font-size:20px;font-weight:700;color:var(--white);margin-bottom:14px}
.nc-context-body{font-family:'Cormorant Garamond',serif;font-size:14px;color:var(--text);line-height:1.75}
.nc-context-body p{margin-bottom:12px}
.nc-context-body p:last-child{margin:0}
```

---

### 2.4 — Add data and render function

Add this JavaScript **after** all existing data arrays and before the `DOMContentLoaded` block:

```javascript
// ═══ NON-CANON DATA ═══
const NONCANON_FILMS = [
  {
    id: 'cr1954',
    type: 'tv',
    typeLabel: 'Television · CBS Climax!',
    banner: 'tv',
    title: 'Casino Royale',
    year: 1954,
    meta: '1954 · Dir. William H. Brown Jr. · CBS / Climax! · 50 mins',
    cast: ['Barry Nelson as Bond','Peter Lorre as Le Chiffre','Linda Christian as Valerie Mathis','Michael Pate as Clarence Leiter'],
    desc: 'The very first screen adaptation of Ian Fleming\'s work — broadcast live on American television on 21 October 1954 as part of the CBS anthology drama series Climax! Bond was reimagined as "Card Sense Jimmy Bond", an American CIA operative, while Felix Leiter became British agent Clarence Leiter. Vesper Lynd and René Mathis were merged into a single character, Valerie Mathis. Peter Lorre\'s le Chiffre remains a brilliantly unsettling performance across any adaptation of the novel.',
    fact: 'Discovered in the 1980s by film historian Jim Schoenberger after decades in a vault, the episode was rediscovered incomplete — the ending and credits were found separately. MGM eventually acquired the rights alongside the 1967 spoof. It was made freely available on YouTube by MGM in December 2020.',
    wiki: 'Casino_Royale_(1954_film)'
  },
  {
    id: 'cr1967',
    type: 'spoof',
    typeLabel: 'Non-EON Parody · Columbia Pictures',
    banner: 'spoof',
    title: 'Casino Royale',
    year: 1967,
    meta: '1967 · Five Directors · Charles K. Feldman Production · 131 mins · $1.2M gross',
    cast: ['David Niven as Sir James Bond','Peter Sellers as Evelyn Tremble','Ursula Andress as The Detainer','Orson Welles as Le Chiffre','Woody Allen as Jimmy Bond','Deborah Kerr as Agent Mimi'],
    desc: 'Producer Charles Feldman had acquired the film rights to Casino Royale — the one Fleming title not purchased by Broccoli and Saltzman. Unable to strike a deal with EON, Feldman produced his own version that began as a straight adaptation before morphing, chaotically, into a sprawling psychedelic spy spoof. Five directors — John Huston, Ken Hughes, Val Guest, Robert Parrish, and Joe McGrath — shot different segments. The film\'s production was famously fractious: Peter Sellers walked off set and refused to film any scenes opposite Orson Welles.',
    fact: '"This is possibly the most indulgent film ever made." — Roger Ebert. Despite the chaos, the film grossed $41.7 million worldwide against a $12 million budget. Orson Welles is said to have insisted on performing magic tricks between every take, reportedly driving the crew to despair.',
    wiki: 'Casino_Royale_(1967_film)'
  },
  {
    id: 'nsna1983',
    type: 'film',
    typeLabel: 'Non-EON Film · Taliafilm / Warner Bros.',
    banner: 'film',
    title: 'Never Say Never Again',
    year: 1983,
    meta: '1983 · Dir. Irvin Kershner · Kevin McClory Production · 134 mins · $160M gross',
    cast: ['Sean Connery as Bond','Klaus Maria Brandauer as Largo','Kim Basinger as Domino','Barbara Carrera as Fatima Blush','Max von Sydow as Blofeld','Edward Fox as M','Rowan Atkinson as Nigel Small-Fawcett'],
    desc: 'Producer Kevin McClory had won the film rights to the Thunderball storyline after a long legal battle with Fleming, having co-written the original script. He used those rights to produce this unofficial remake — effectively a new version of Thunderball — released the same year as EON\'s Octopussy. Director Irvin Kershner (The Empire Strikes Back) was chosen personally by Connery. The script was extensively rewritten by Dick Clement and Ian La Frenais after problems with the original screenplay, though they went uncredited. The title was suggested by Connery\'s wife Micheline, referencing his vow never to play Bond again after Diamonds Are Forever.',
    fact: 'The two films competed directly at the box office in 1983: Octopussy opened first and grossed $187.5M worldwide; Never Say Never Again earned $160M. Critics generally preferred the unofficial version. It remains the only non-EON Bond film to feature a genuine member of the Connery-era cast in a lead role — Bernie Casey as Felix Leiter, the first Black actor to play the character.',
    wiki: 'Never_Say_Never_Again'
  }
];

const NONCANON_BOOKS = [
  {
    type: 'book',
    typeLabel: 'Authorised Novel',
    banner: 'book',
    title: 'Colonel Sun',
    year: 1968,
    meta: '1968 · Kingsley Amis (as Robert Markham) · Glidrose Productions',
    desc: 'The first continuation Bond novel, written by Kingsley Amis under the pseudonym Robert Markham and authorised by Glidrose Productions. Set after OHMSS but without mentioning Tracy\'s death, it sees Bond and M targeted by Colonel Sun Liang-Tan of Chinese military intelligence. Darker and more literary than many of Fleming\'s own later works, it was warmly received by critics but passed over by EON as a film vehicle. Amis captured Fleming\'s style without pastiche, giving Bond a rare moment of genuine moral crisis.',
    fact: 'Amis also wrote The Book of Bond (1965) under the pseudonym "Lt.-Col. William \'Bill\' Tanner" — a tongue-in-cheek manual for living the 007 lifestyle, authorised by Glidrose and formatted identically to the Pan paperback editions of the Fleming novels.'
  },
  {
    type: 'book',
    typeLabel: 'Non-Authorised Novel',
    banner: 'book',
    title: 'The Spy Who Loved Me (novel)',
    year: 1962,
    meta: '1962 · Ian Fleming · Jonathan Cape — Fleming\'s most experimental',
    desc: 'Technically canonical as a Fleming original, but included here because Fleming himself considered it a failure and insisted his publishers only sell the title to EON — never the text. He hated it so much he forbade reprinting it in his lifetime. It is the only Fleming Bond novel told entirely from a woman\'s point of view: Canadian Vivienne Michel, who encounters Bond by accident. The film adaptation uses only the title. Fleming considered withdrawing it entirely before his death.'
  },
  {
    type: 'book',
    typeLabel: 'Unauthorised Novel',
    banner: 'book',
    title: 'The Authorized Biography of 007',
    year: 1973,
    meta: '1973 · John Pearson · Sidgwick and Jackson',
    desc: 'John Pearson — who had written the authorised biography of Ian Fleming — produced this unique volume treating James Bond as a real person. It traces Bond\'s life from his parents\' death in 1941 through his career, retirement, and beyond. Authorised by Glidrose and widely praised as a brilliant piece of creative non-fiction. Pearson invented a backstory for the character that Fleming himself never fully committed to, including Bond\'s Eton expulsion, his time in the Navy, and his post-retirement years.',
    fact: 'The biography introduces details — including Bond\'s Scottish ancestry, his aunt Charmian, and his nephew James — that have since become widely accepted Bond lore, even in the official films and continuation novels.'
  },
  {
    type: 'comic',
    typeLabel: 'Newspaper Comic Strip',
    banner: 'comic',
    title: 'Daily Express Strip',
    year: 1958,
    meta: '1958–1983 · John McLusky & Yaroslav Horak (art) · Jim Lawrence (scripts)',
    desc: 'Running for 25 years in the Daily Express, the Bond comic strip adapted all of Fleming\'s novels and then continued with original stories. Artist John McLusky drew the early strips; Yaroslav Horak took over in 1966 and defined the visual style for most of the run. Writer Jim Lawrence produced the majority of the original scripts after the Fleming adaptations were exhausted. The strip ran to 52 story arcs — more Bond adventures than any other single medium outside the novels.',
    fact: 'The strip was briefly cancelled in 1962 after Lord Beaverbrook and Fleming fell out over rights to "The Living Daylights" — which Fleming had sold to the Sunday Times, a rival paper. They reconciled and the strip resumed in 1964 with On Her Majesty\'s Secret Service.'
  },
  {
    type: 'comic',
    typeLabel: 'Modern Comics',
    banner: 'comic',
    title: 'Dynamite Comics (2015–)',
    year: 2015,
    meta: '2015–present · Dynamite Entertainment · Various writers and artists',
    desc: 'Since 2015, Dynamite Entertainment has published a range of Bond comics under licence from the Fleming estate. The inaugural series, VARGR, was written by Warren Ellis and drew directly from the Fleming source material for tone. Subsequent series have included Eidolon (Ellis), Kill Chain, The Body (Kieron Gillen), and several event miniseries. The books are noted for treating Bond as a morally complex Cold War relic rather than an action-film archetype.',
    fact: 'Dark Horse Comics held the licence before Dynamite, publishing several Bond miniseries in the early 1990s during the gap between Licence to Kill and GoldenEye. Marvel Comics published a 12-issue James Bond Jr. tie-in comic in 1992, adapting the animated TV series.'
  },
  {
    type: 'comic',
    typeLabel: 'Animated Series',
    banner: 'comic',
    title: 'James Bond Jr.',
    year: 1991,
    meta: '1991–1992 · Animation · 65 episodes · First Choice / Murakami Wolf Swenson',
    desc: 'An animated television series following James Bond\'s teenage nephew (confusingly also named James Bond Jr.) as he attends Warfield Academy and foils SCUM — the Saboteurs and Criminals United in Mayhem — and recurring villain Dr. No\'s son. Produced during the lengthy legal hiatus between Licence to Kill and GoldenEye, it ran to 65 episodes on American syndication and ITV in the UK. The character bore no relation to Fleming\'s novels.',
    fact: 'The series was accompanied by a 12-issue Marvel Comics tie-in and a Nintendo game. A one-off children\'s novel titled James Bond Jr. had also been published in 1967 — featuring 007\'s nephew attending Eton — with no connection to the later cartoon.'
  }
];

const NONCANON_CONTEXT = [
  {
    title: 'The Rights Maze — Why Three Casino Royales Exist',
    body: `<p>When Broccoli and Saltzman acquired the rights to Ian Fleming's Bond novels in 1961, one critical title was missing: <em>Casino Royale</em>. Fleming had sold the rights to American producer Gregory Ratoff in 1955 for a CBS television adaptation that aired in 1954. After Ratoff died in 1960, the rights passed to producer Charles K. Feldman.</p>
<p>Feldman initially approached EON to co-produce a proper Casino Royale adaptation, but negotiations collapsed. Unable to use the EON template, Feldman pivoted to a parody — hiring five directors, recruiting a cast of global stars, and producing the chaotic 1967 spoof that shares almost nothing with Fleming's novel beyond character names and a casino setting.</p>
<p>EON eventually acquired the Casino Royale rights in the early 2000s from MGM (which had bought them alongside the 1967 film), clearing the path for Daniel Craig's definitive 2006 adaptation. The 1954 TV episode came along with the MGM deal.</p>`
  },
  {
    title: 'Kevin McClory and the Thunderball War',
    body: `<p>The Thunderball rights dispute is one of the most complex and protracted legal battles in entertainment history. In the late 1950s, Ian Fleming collaborated with producer Kevin McClory and screenwriter Jack Whittingham on an original Bond film treatment. When negotiations collapsed, Fleming incorporated elements of the treatment into his 1961 novel Thunderball without crediting his collaborators.</p>
<p>McClory sued. In 1963 — the same year Dr. No was released — a settlement was reached: McClory received a co-producer credit on the 1965 EON film Thunderball, with the right to produce his own adaptation after ten years. He used those rights in 1983 to produce Never Say Never Again, the only non-EON Bond film to directly compete with an EON release in the same year (Octopussy). McClory attempted further Bond productions throughout his life — including a project called Warhead 2000 in the 1990s — but was blocked by courts each time. He died in 2006; the Thunderball rights eventually reverted cleanly to the Fleming estate.</p>`
  },
  {
    title: 'The Parody Landscape — From Spoof to Icon',
    body: `<p>Bond's cultural dominance inspired hundreds of parodies and imitations from the 1960s onward. The most enduring is the Austin Powers franchise (1997–2002), which Mike Myers built around Connery-era Bondmania — Dr. Evil mirrors Blofeld, Random Task is Oddjob with a shoe, and the film titles directly spoof EON productions. MGM briefly pursued legal action against <em>Goldmember</em> before settling for a trailer slot for Die Another Day.</p>
<p>Earlier pastiches include Our Man Flint (1966) with James Coburn, the Matt Helm series with Dean Martin (1966–1969), and the Eurospy wave of Italian productions that flooded cinemas between 1965 and 1968. None matched the original, but together they proved that Bond had not just launched a franchise but invented a genre.</p>
<p>The Daily Express comic strip (1958–1983) occupies a unique position: technically licensed and authorised, running longer than any other single Bond medium, yet largely unknown to modern audiences. Its 52 story arcs include every Fleming novel plus dozens of original adventures — more Bond content than the film series contains, adapted with craft and fidelity.</p>`
  }
];

// ═══ RENDER NON-CANON ═══
function renderNonCanon(){
  // Films tab
  const fg = document.getElementById('nc-films');
  if(fg){
    const grid = document.createElement('div');
    grid.className = 'nc-grid';
    NONCANON_FILMS.forEach(f => {
      const card = document.createElement('div');
      card.className = 'nc-card';
      card.innerHTML = `
        <div class="nc-card-banner ${f.banner}"></div>
        <div class="nc-body">
          <div class="nc-tag ${f.type}">${f.typeLabel}</div>
          <div class="nc-title">${f.title} <span style="font-family:'Oswald',sans-serif;font-size:16px;font-weight:300;color:rgba(201,168,76,.6)">(${f.year})</span></div>
          <div class="nc-meta">${f.meta}</div>
          <div class="nc-desc">${f.desc}</div>
          ${f.fact ? `<div class="nc-fact">${f.fact}</div>` : ''}
          <div class="nc-cast">${f.cast ? f.cast.map(c=>`<span class="nc-cast-pill">${c}</span>`).join('') : ''}</div>
        </div>`;
      grid.appendChild(card);
    });
    fg.appendChild(grid);
  }

  // Books tab
  const bg = document.getElementById('nc-books');
  if(bg){
    const grid = document.createElement('div');
    grid.className = 'nc-grid';
    NONCANON_BOOKS.forEach(b => {
      const card = document.createElement('div');
      card.className = 'nc-card';
      card.innerHTML = `
        <div class="nc-card-banner ${b.banner}"></div>
        <div class="nc-body">
          <div class="nc-tag ${b.type}">${b.typeLabel}</div>
          <div class="nc-title">${b.title} <span style="font-family:'Oswald',sans-serif;font-size:16px;font-weight:300;color:rgba(201,168,76,.6)">(${b.year})</span></div>
          <div class="nc-meta">${b.meta}</div>
          <div class="nc-desc">${b.desc}</div>
          ${b.fact ? `<div class="nc-fact">${b.fact}</div>` : ''}
        </div>`;
      grid.appendChild(card);
    });
    bg.appendChild(grid);
  }

  // Context tab
  const cg = document.getElementById('nc-context');
  if(cg){
    const wrap = document.createElement('div');
    wrap.className = 'nc-context-wrap';
    NONCANON_CONTEXT.forEach(c => {
      const block = document.createElement('div');
      block.className = 'nc-context-block';
      block.innerHTML = `<div class="nc-context-title">${c.title}</div><div class="nc-context-body">${c.body}</div>`;
      wrap.appendChild(block);
    });
    cg.appendChild(wrap);
  }
}

function switchNcTab(e, id){
  document.querySelectorAll('.nc-tab').forEach(b => b.classList.remove('active'));
  document.querySelectorAll('.nc-panel').forEach(p => p.style.display = 'none');
  e.target.classList.add('active');
  const panel = document.getElementById(id);
  if(panel) panel.style.display = 'block';
}
```

---

### 2.5 — Call renderNonCanon in init block

In the `DOMContentLoaded` block, add `renderNonCanon();` immediately after `renderBooks();`.

If you are implementing the lazy render IntersectionObserver from the previous prompt, add `'noncanon': renderNonCanon` to the `renderMap` object and observe the `#noncanon` section, rather than calling it immediately.

---

## Delivery checklist

Before submitting the updated file, verify:

- [ ] All `wiki:` values in CHARACTERS, BOND_GIRLS, and CREATIVES arrays have been updated to the correct titles listed in Part 1
- [ ] Film `img:` URL fixes applied for the four named films
- [ ] No other data fields (names, bios, dates, RT scores etc.) have been altered
- [ ] `#noncanon` section exists in the HTML between `#books` and `#actors`
- [ ] Nav link `<a href="#noncanon">Non-Canon</a>` exists in both desktop nav and mobile drawer
- [ ] `aria-labelledby="sh-noncanon"` on the section and `id="sh-noncanon"` on the h2 are present
- [ ] Three tab panels render: Films & TV (3 cards), Books & Comics (6 cards), Rights & History (3 context blocks)
- [ ] Tab switching hides/shows panels correctly
- [ ] `renderNonCanon()` is called in the DOMContentLoaded block (or added to lazy render map)
- [ ] CSS classes `nc-card`, `nc-grid`, `nc-tabs`, `nc-panel`, `nc-card-banner` etc. all exist in the style block
- [ ] File is still a single `.html` file with no external dependencies added
- [ ] File opens in browser with no console errors
- [ ] Non-canon section scrolls from nav link correctly
