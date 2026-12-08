# Dataviz Radar – QN

Dataviz interattive per la sezione Radar di Quotidiano Nazionale, pubblicate con GitHub Pages e incorporate nel CMS con un iframe.

Indice con anteprime e snippet: https://guidotomb.github.io/Radar/

## Dataviz

| Dataviz | URL | Dati | Fonte | Note |
|---|---|---|---|---|
| Se si votasse oggi, la maggioranza Ursula non ci sarebbe più | https://guidotomb.github.io/Radar/ue-emiciclo/ | `data/ue-gruppi.csv` | Parlamento europeo; Politico, Poll of Polls (proiezione del 3 dicembre 2026) | Tre viste: europee 2024, composizione di dicembre 2026, proiezione Politico del 3 dicembre 2026 (somma 719 per arrotondamento; «Altri» = 26 nuovi partiti, 8 tra S&D e Verdi, 7 tra Ppe e Renew). Campi: Europa di Draghi = Ppe, S&D, Renew, Verdi; Europa delle nazioni = Patrioti, Esn; in mezzo = Ecr, Sinistra. Composizione «oggi» da ricontrollare sul sito del Parlamento europeo prima di ogni ripubblicazione. |
| Due idee di Europa, gruppo per gruppo | https://guidotomb.github.io/Radar/ue-gruppi/ | `data/ue-gruppi.csv, data/ue-posizioni.csv` | Parlamento europeo; Politico, Poll of Polls; posizioni: elaborazione su programmi e voti dei gruppi | Posizioni prevalenti (Sì / No / Diviso) su debito comune, difesa, voto a maggioranza, Green Deal, Ucraina: valutazione Radar, con nota per ogni voce. Esclusi i non iscritti. |
| Chi governa l'Europa e l'asse che sogna Le Pen | https://guidotomb.github.io/Radar/ue-mappa/ | `data/ue-paesi.csv, data/ue-europa.json` | Consiglio europeo, Eurostat (popolazione al 1° gennaio 2025) | Famiglia europea di chi rappresenta ogni Paese al Consiglio europeo (dicembre 2026). Spagna: Sánchez in carica fino all'investitura di Feijóo (non prima del 23 dicembre). Asse Francia-Italia-Spagna-Polonia = 47,3% della popolazione Ue, calcolato dal CSV. Confini Natural Earth (world-atlas). |
| Il calendario che deciderà tra le due Europe | https://guidotomb.github.io/Radar/ue-calendario/ | `data/ue-calendario.csv` | Consiglio europeo, governo francese, cronache di stampa | Tappe equidistanti (non in scala temporale). «Oggi» fissato all'8 dicembre 2026 nel codice: aggiornare se si ripubblica. Date incerte (politiche in Italia e Polonia) con cerchio tratteggiato. |
| I voli costano quasi il doppio del 2019 | https://guidotomb.github.io/Radar/voli-prezzi/ | `data/voli-prezzi.csv` | Eurostat, indice armonizzato dei prezzi al consumo (Hicp) | Indice del trasporto aereo passeggeri (2015 = 100), gennaio 2019 - ottobre 2026. +86% = media 2025 su media 2019, calcolato dal CSV. Pulsanti per evidenziare dicembre o agosto. 2020 segnalato come anno della pandemia. |
| Per tornare al Sud a Natale in aereo si spende fino a 561 euro | https://guidotomb.github.io/Radar/voli-mappa/ | `data/voli-tratte.csv, data/voli-citta.csv, data/voli-treni.csv, data/voli-confini.geojson` | Assoutenti, rilevazione su Skyscanner e sui siti di Trenitalia e Italo del 2 dicembre 2026; confini Natural Earth | Prezzo minimo andata e ritorno 23 dicembre - 6 gennaio: 33 tratte aeree da 9 città e 6 tariffe ferroviarie. Natale 2025 (tooltip) da Assoutenti, rilevazioni di fine novembre e inizio dicembre 2025, solo per 6 tratte. Coordinate indicative. |
| A Natale i voli in Italia costano più del doppio che a gennaio | https://guidotomb.github.io/Radar/voli-natale-gennaio/ | `data/voli-natale-gennaio.csv` | Altroconsumo, rilevazioni di novembre 2025 e novembre 2026 su Skyscanner | Media delle cinque offerte più economiche andata e ritorno da Milano e Roma, 24 tratte (16 italiane). Natale 2026: 19 dicembre - 2 gennaio, gennaio: 9-23 gennaio 2027. Natale 2025: 20 dicembre - 2 gennaio, gennaio: 10-22 gennaio 2026. Titolo e percentuali calcolati dal CSV; differenze arrotondate (Altroconsumo tronca: 691% su Milano-Catania). |
| Le banche segnalano in tre settimane, la Pa in più di un anno | https://guidotomb.github.io/Radar/riciclaggio-segnalazioni/ | `data/riciclaggio-tempi-segnalazione.csv` | Uif, Quaderno dell'antiriciclaggio, I semestre 2026 | Valori mediani in giorni tra operazione e segnalazione (Tav. b.4). Mediana di tutte le segnalazioni: 23 giorni. Il rapporto 397/23 nel big number è calcolato. |
| Le regole stringono, i clan cambiano strada | https://guidotomb.github.io/Radar/riciclaggio-cronologia/ | `data/riciclaggio-cronologia.csv, data/riciclaggio-cronologia-oggi.csv` | Normattiva; Banca d'Italia; Bce; Amministrazione federale svizzera; Uif, Rapporto annuale 2025; Guardia di Finanza | Nella linea del tempo solo eventi con data certa. Gli strumenti documentati dal Rapporto Uif 2025 (Iban virtuali, riciclaggio come servizio, criptovalute) sono in un riquadro a parte, senza anno. |
| Underground banking, così la banca clandestina ripulisce il denaro dei clan | https://guidotomb.github.io/Radar/riciclaggio-underground-banking/ | `data/riciclaggio-underground-banking.csv` | Guardia di Finanza; Uif, Rapporto annuale 2025 | Schema semplificato sul meccanismo della banca occulta di Pero (Guardia di Finanza, ottobre 2026): commissione 2-5%, conti in Lussemburgo, Lituania e Germania. Dettagli di ogni fase al passaggio del cursore. |
| Trentacinque anni di leggi sugli animali di casa | https://guidotomb.github.io/Radar/animali-leggi/ | `data/animali-tappe.csv` | Normattiva; Camera dei deputati; Senato della Repubblica; bollettini regionali | Solo norme in vigore: leggi nazionali e norme regionali sulla sepoltura. Dal 2015 l'asse del tempo si allarga (segnalato nel grafico). Lombardia 2019: norma impugnata dal governo, operativa con il regolamento regionale 4/2022. |
| Più tutele per gli animali, nessun permesso per chi li perde | https://guidotomb.github.io/Radar/animali-tutele/ | `data/animali-tutele.csv` | Normattiva; Camera dei deputati; Senato della Repubblica; bollettini regionali | Tutele in vigore in tutta Italia, solo in alcune Regioni e proposte non ancora approvate (C. 2453 Dori, C. 2187 Zanella e abbinate, C. 2525 Cherchi, proposte regionali in Veneto). Esclusi gli accordi aziendali. |
| Sepolti accanto al padrone: si può in sette Regioni | https://guidotomb.github.io/Radar/animali-sepoltura/ | `data/animali-sepoltura-regioni.csv, data/animali-sepoltura-luoghi.csv, data/animali-regioni.geojson` | Bollettini ufficiali e consigli regionali; Comuni; Agi; confini regionali Istat | Ceneri con il proprietario: Lombardia, Piemonte, Liguria, Abruzzo, Toscana, Campania, Umbria. In grigio le Regioni dove non risultano norme specifiche. Cimiteri e Comuni: selezione di luoghi noti, coordinate indicative. Confini semplificati. |
| La guerra in Ucraina arriva in Libia, tra le basi delle potenze straniere | https://guidotomb.github.io/Radar/libia-mappa/ | `data/libia-luoghi.csv, data/libia-confini.json` | Reuters; Panel di esperti Onu sulla Libia (S/2026/224); Nga e Tearline; Congresso Usa; Asharq Al-Awsat; Agenzia Nova; confini Natural Earth | Aree di controllo indicative (sfumate dove il controllo è incerto); linea del fronte a ovest di Sirte. Posizioni in mare di Angara e Arctic Metagaz indicative. Presenza ucraina secondo fonti della sicurezza libica (Reuters). Distanza Bengasi–Siracusa calcolata. |
| Per 755 comuni italiani Bengasi è più vicina di Milano | https://guidotomb.github.io/Radar/libia-distanze/ | `data/libia-distanze-comuni.csv, data/libia-confini.json` | Istat, confini dei comuni al 1° gennaio 2026; Natural Earth | Distanze in linea d'aria (sfera, raggio 6.371 km) dal centroide geometrico di ogni comune al porto di Bengasi (32,11 N; 20,06 E): calcolo Radar. Milano e Roma: centroidi dei due comuni. Il numero nel titolo è calcolato dal CSV. |
| Migranti, gas e soldati: gli interessi italiani in Libia passano da Tripoli | https://guidotomb.github.io/Radar/libia-italia/ | `data/libia-italia.csv` | Unhcr, Agi, Ice, ItaliaOggi, Eni, Agenzia Nova, Euronews | Interscambio gennaio-aprile 2025 ricavato dalla crescita del 29,5% del 2026 (ItaliaOggi). Quota Libia sugli arrivi: Unhcr, primi otto mesi 2026. |
| I 42 siti contaminati di interesse nazionale in Italia | https://guidotomb.github.io/Radar/sin-mappa/ | `data/sin-siti.csv, data/sin-bonifiche.csv, data/sin-regioni.geojson` | Ispra su dati del ministero dell'Ambiente (giugno 2024); Legambiente; Regioni e Arpa | Attività prevalente: elaborazione Radar. Stato delle bonifiche: quota di superficie con procedimento concluso (Ispra, Tabella 3); per alcuni siti riferita a una parte dell'area. Giugliano senza superficie nei dati 2024. |
| Caffaro, il sito inquinato di Brescia in numeri | https://guidotomb.github.io/Radar/sin-caffaro/ | `data/sin-caffaro-numeri.csv, data/sin-caffaro-suolo.csv, data/sin-caffaro-timeline.csv` | Legambiente su dati del ministero dell'Ambiente (giugno 2024); Comune di Brescia; Ats Brescia; Il Giorno | Waffle: 262 ettari di suolo per stato del procedimento (MASE, giugno 2024). Cronologia da Legambiente, Comune di Brescia e Ats. |
| Meno bar, più ristoranti: come cambia l'Italia | https://guidotomb.github.io/Radar/bar-ristoranti/ | `data/bar-ristoranti.csv` | FIPE–Centro Studi Tagliacarne, *Pubblici esercizi e movida*, giugno 2026, p. 7 | Il dato 2025 si riferisce al primo semestre. |
| Non tutti i bar scomparsi hanno chiuso | https://guidotomb.github.io/Radar/bar-uscite/ | `data/bar-uscite.csv` | FIPE, *Rapporto Ristorazione 2026*, p. 46, su dati InfoCamere | Valori del testo FIPE (p. 46), non quelli invertiti nella figura. Le destinazioni sono solo quote sulle 4.679 riclassificazioni: la fonte non dà i conteggi. |
| La giornata del bar italiano | https://guidotomb.github.io/Radar/bar-giornata/ | `data/bar-giornata.csv, data/bar-giornata-totale.csv` | FIPE, *Rapporto Ristorazione 2026*, pp. 46-47, su dati TradeLab | Quote per occasione di consumo, 2025: nessuna distribuzione per ora. Le visite in miliardi per occasione sono un calcolo Radar. |
| Gli italiani escono meno: le pause pagano il prezzo più alto | https://guidotomb.github.io/Radar/visite-occasioni/ | `data/visite-occasioni.csv` | FIPE–TradeLab, *Rapporto Ristorazione 2026*, p. 110 | Visite nell'intero mercato dei consumi alimentari fuori casa, non solo nei bar. Nessuna attribuzione di cause. |
| Pochi giovani e pochissime donne alla guida degli autobus | https://guidotomb.github.io/Radar/autisti-eta-genere/ | `data/autisti-eta.csv, data/autisti-donne.csv` | Basco&T, in Agens 2025 | Età e genere vengono dalla stessa rilevazione ma non sono incrociati. Confronto europeo (IRU 2023) solo in nota. |
| Nei Paesi Bassi manca un autista su cinque | https://guidotomb.github.io/Radar/autisti-europa/ | `data/autisti-europa.csv, data/autisti-europa-confini.geojson` | IRU, Driver Shortage Report 2023; confini © EuroGeographics (GISCO) | Francia come intervallo (7-11%). Paesi senza stima nazionale in grigio. Confini GISCO 20M 2020, semplificati. |
| Le patenti per guidare l'autobus sono crollate | https://guidotomb.github.io/Radar/autisti-patenti-d/ | `data/autisti-patenti-d.csv` | MIT, Esiti esami 2011 e 2025; Agens 2025 (2004-2005) | Esami superati, non persone. −79% calcolato sul 2001, come nell'articolo. |
| Diventare autista può costare più di tre stipendi | https://guidotomb.github.io/Radar/autisti-costi-patente/ | `data/autisti-costi.csv` | MIT, Ccnl autoferrotranvieri, ACI, autoscuole e agenzie per il lavoro | Forchette di costo indicative. Stipendio netto d'ingresso: stima Radar sul minimo contrattuale (parametro 140, 14 mensilità). Selettore per fascia d'età (18-35 anni con bonus, oltre 35 senza). Fondi del bonus esauriti. |
| Reddito di libertà, come è diviso il fondo 2026 | https://guidotomb.github.io/Radar/reddito-liberta-regioni/ | `data/rdl-regioni.csv, data/regioni-italia.geojson` | Dipartimento per le Pari opportunità, Inps (messaggio 3110/2026), Istat, Il Resto del Carlino | Budget 2026 = quote statali (10 + 1 + 5,5 milioni) + straordinaria (3,9 milioni). La quota di 5,5 milioni è ripartita con lo stesso criterio demografico (popolazione femminile 18-67 anni). Assegni pieni = budget / 6.360 €. Richieste di aiuto al 1522 nel 2024 ogni 100mila donne 18-67: calcolo Radar. Per l'Istat sono le persone che chiamano per chiedere aiuto per sé o per segnalare casi di violenza. Trentino-Alto Adige fuori dal riparto. Confini regionali semplificati. |
| Anche nello stesso ruolo, le donne guadagnano meno | https://guidotomb.github.io/Radar/retribuzioni-inquadramento/ | `data/retribuzioni-inquadramento.csv` | ODM Consulting (Gi Group Holding), Rapporto retribuzioni 2026 | Divario = (uomini − donne) / uomini. Data «è come se lavorasse gratis dal»: giorni non pagati = divario × 365, arrotondati, contati dal 31 dicembre. Mesi di reddito di libertà = differenza / 530 €. |
| Ogni 25 novembre il 1522 squilla di più | https://guidotomb.github.io/Radar/1522-settimane/ | `data/1522-settimanale.csv` | Istat su dati del Dipartimento per le Pari opportunità | Richieste di aiuto per settimana (domenica-sabato; per l'Istat, chi chiama per chiedere aiuto per sé o per segnalare casi di violenza), gennaio 2013 - settembre 2024; escluse le settimane spezzate a inizio e fine anno. Gennaio-inizio febbraio 2023 incompleto (chiamate senza provincia): tratteggiato ed escluso dalle medie. Dal 2025 cambia la registrazione: dati non confrontabili. |

## Aggiornare un grafico

Ogni pagina legge il proprio CSV da `data/` (separatore `;`, virgola decimale, UTF-8): per aggiornare i numeri basta modificare il CSV.

## Snippet per il CMS

Lo script va incollato inline (mai richiamato da un file esterno). Se in un articolo ci sono più dataviz, può restare in ognuna: si attiva una volta sola.

### Se si votasse oggi, la maggioranza Ursula non ci sarebbe più

```html
<iframe src="https://guidotomb.github.io/Radar/ue-emiciclo/" width="100%" height="987" frameborder="0" scrolling="no" title="Se si votasse oggi, la maggioranza Ursula non ci sarebbe più"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Due idee di Europa, gruppo per gruppo

```html
<iframe src="https://guidotomb.github.io/Radar/ue-gruppi/" width="100%" height="1497" frameborder="0" scrolling="no" title="Due idee di Europa, gruppo per gruppo"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Chi governa l'Europa e l'asse che sogna Le Pen

```html
<iframe src="https://guidotomb.github.io/Radar/ue-mappa/" width="100%" height="1093" frameborder="0" scrolling="no" title="Chi governa l'Europa e l'asse che sogna Le Pen"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Il calendario che deciderà tra le due Europe

```html
<iframe src="https://guidotomb.github.io/Radar/ue-calendario/" width="100%" height="504" frameborder="0" scrolling="no" title="Il calendario che deciderà tra le due Europe"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### I voli costano quasi il doppio del 2019

```html
<iframe src="https://guidotomb.github.io/Radar/voli-prezzi/" width="100%" height="696" frameborder="0" scrolling="no" title="I voli costano quasi il doppio del 2019"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Per tornare al Sud a Natale in aereo si spende fino a 561 euro

```html
<iframe src="https://guidotomb.github.io/Radar/voli-mappa/" width="100%" height="914" frameborder="0" scrolling="no" title="Per tornare al Sud a Natale in aereo si spende fino a 561 euro"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### A Natale i voli in Italia costano più del doppio che a gennaio

```html
<iframe src="https://guidotomb.github.io/Radar/voli-natale-gennaio/" width="100%" height="911" frameborder="0" scrolling="no" title="A Natale i voli in Italia costano più del doppio che a gennaio"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Le banche segnalano in tre settimane, la Pa in più di un anno

```html
<iframe src="https://guidotomb.github.io/Radar/riciclaggio-segnalazioni/" width="100%" height="612" frameborder="0" scrolling="no" title="Le banche segnalano in tre settimane, la Pa in più di un anno"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Le regole stringono, i clan cambiano strada

```html
<iframe src="https://guidotomb.github.io/Radar/riciclaggio-cronologia/" width="100%" height="1914" frameborder="0" scrolling="no" title="Le regole stringono, i clan cambiano strada"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Underground banking, così la banca clandestina ripulisce il denaro dei clan

```html
<iframe src="https://guidotomb.github.io/Radar/riciclaggio-underground-banking/" width="100%" height="726" frameborder="0" scrolling="no" title="Underground banking, così la banca clandestina ripulisce il denaro dei clan"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Trentacinque anni di leggi sugli animali di casa

```html
<iframe src="https://guidotomb.github.io/Radar/animali-leggi/" width="100%" height="780" frameborder="0" scrolling="no" title="Trentacinque anni di leggi sugli animali di casa"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Più tutele per gli animali, nessun permesso per chi li perde

```html
<iframe src="https://guidotomb.github.io/Radar/animali-tutele/" width="100%" height="1530" frameborder="0" scrolling="no" title="Più tutele per gli animali, nessun permesso per chi li perde"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Sepolti accanto al padrone: si può in sette Regioni

```html
<iframe src="https://guidotomb.github.io/Radar/animali-sepoltura/" width="100%" height="730" frameborder="0" scrolling="no" title="Sepolti accanto al padrone: si può in sette Regioni"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### La guerra in Ucraina arriva in Libia, tra le basi delle potenze straniere

```html
<iframe src="https://guidotomb.github.io/Radar/libia-mappa/" width="100%" height="1180" frameborder="0" scrolling="no" title="La guerra in Ucraina arriva in Libia, tra le basi delle potenze straniere"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Per 755 comuni italiani Bengasi è più vicina di Milano

```html
<iframe src="https://guidotomb.github.io/Radar/libia-distanze/" width="100%" height="870" frameborder="0" scrolling="no" title="Per 755 comuni italiani Bengasi è più vicina di Milano"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Migranti, gas e soldati: gli interessi italiani in Libia passano da Tripoli

```html
<iframe src="https://guidotomb.github.io/Radar/libia-italia/" width="100%" height="600" frameborder="0" scrolling="no" title="Migranti, gas e soldati: gli interessi italiani in Libia passano da Tripoli"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Meno bar, più ristoranti: come cambia l'Italia

```html
<iframe src="https://guidotomb.github.io/Radar/bar-ristoranti/" width="100%" height="790" frameborder="0" scrolling="no" title="Meno bar, più ristoranti: come cambia l'Italia"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Non tutti i bar scomparsi hanno chiuso

```html
<iframe src="https://guidotomb.github.io/Radar/bar-uscite/" width="100%" height="950" frameborder="0" scrolling="no" title="Non tutti i bar scomparsi hanno chiuso"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### La giornata del bar italiano

```html
<iframe src="https://guidotomb.github.io/Radar/bar-giornata/" width="100%" height="700" frameborder="0" scrolling="no" title="La giornata del bar italiano"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Gli italiani escono meno: le pause pagano il prezzo più alto

```html
<iframe src="https://guidotomb.github.io/Radar/visite-occasioni/" width="100%" height="910" frameborder="0" scrolling="no" title="Gli italiani escono meno: le pause pagano il prezzo più alto"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Pochi giovani e pochissime donne alla guida degli autobus

```html
<iframe src="https://guidotomb.github.io/Radar/autisti-eta-genere/" width="100%" height="820" frameborder="0" scrolling="no" title="Pochi giovani e pochissime donne alla guida degli autobus"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Nei Paesi Bassi manca un autista su cinque

```html
<iframe src="https://guidotomb.github.io/Radar/autisti-europa/" width="100%" height="760" frameborder="0" scrolling="no" title="Nei Paesi Bassi manca un autista su cinque"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Le patenti per guidare l'autobus sono crollate

```html
<iframe src="https://guidotomb.github.io/Radar/autisti-patenti-d/" width="100%" height="650" frameborder="0" scrolling="no" title="Le patenti per guidare l&#x27;autobus sono crollate"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Diventare autista può costare più di tre stipendi

```html
<iframe src="https://guidotomb.github.io/Radar/autisti-costi-patente/" width="100%" height="670" frameborder="0" scrolling="no" title="Diventare autista può costare più di tre stipendi"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Reddito di libertà, come è diviso il fondo 2026

```html
<iframe src="https://guidotomb.github.io/Radar/reddito-liberta-regioni/" width="100%" height="1080" frameborder="0" scrolling="no" title="Reddito di libertà, come è diviso il fondo 2026"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Anche nello stesso ruolo, le donne guadagnano meno

```html
<iframe src="https://guidotomb.github.io/Radar/retribuzioni-inquadramento/" width="100%" height="720" frameborder="0" scrolling="no" title="Anche nello stesso ruolo, le donne guadagnano meno"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```

### Ogni 25 novembre il 1522 squilla di più

```html
<iframe src="https://guidotomb.github.io/Radar/1522-settimane/" width="100%" height="750" frameborder="0" scrolling="no" title="Ogni 25 novembre il 1522 squilla di più"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://guidotomb.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```
