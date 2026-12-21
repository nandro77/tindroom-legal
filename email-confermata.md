---
title: Email confermata
lang: it
noindex: true
---

<div id="esito-ok" markdown="1">

# Indirizzo confermato

Il tuo indirizzo email è confermato. **Torna nell’app Tindroom e accedi** con la tua email e la tua password.

</div>

<div id="esito-errore" markdown="1" hidden>

# Il link non è più valido

Forse è scaduto, oppure è già stato usato.

Apri l’app Tindroom e accedi con la tua email e la tua password. Se l’indirizzo è già confermato entri normalmente; altrimenti l’app ti porta a **Controlla la tua email**, dove puoi farti mandare un nuovo link.

</div>

<p id="apri-app" hidden><a href="tindroom://" style="display:inline-block;padding:12px 24px;border-radius:12px;background:#2A5D63;color:#fff;font-weight:600">Apri Tindroom</a></p>

Hai bisogno di aiuto? Scrivi all’[assistenza](assistenza.md).

<script>
  // Il link di conferma arriva qui con l'esito nell'indirizzo: i codici di
  // accesso (#access_token=…) se è riuscita, #error=… se il link è scaduto o
  // già usato. Si guarda solo se c'è un errore, poi l'indirizzo si ripulisce:
  // i codici non restano nella barra né nella cronologia del browser.
  //
  // LA SESSIONE SI CHIUDE SUBITO. Aprendo il link, il server di Supabase
  // conferma l'indirizzo e crea anche un accesso, prima di arrivare qui: la
  // pagina non lo usa, ma restava aperto in «Email, password e dispositivi»
  // («Chrome su Android»; report QA PrimeTestLab n. 1, M-03). Con ambito
  // «local» si chiude solo quello: gli altri dispositivi restano dentro.
  // Indirizzo e chiave pubblica del progetto li mette scripts/build-legal-site.cjs.
  (function () {
    var PROGETTO = 'https://gubuvroloxpaicvxuyhf.supabase.co';
    var CHIAVE = 'sb_publishable_unIHNK0KRgjUSv3VTQM5Kg_K4WTqZls';
    function chiudiSessione(dati) {
      var codice = new URLSearchParams(dati).get('access_token');
      if (!codice || !PROGETTO || !CHIAVE) return;
      // keepalive: la richiesta arriva anche se la pagina si chiude subito.
      // Se non riesce, l'indirizzo è confermato lo stesso.
      fetch(PROGETTO + '/auth/v1/logout?scope=local', {
        method: 'POST',
        headers: { apikey: CHIAVE, Authorization: 'Bearer ' + codice },
        keepalive: true
      }).catch(function () {});
    }
    function aggiorna() {
      if (!location.hash && !location.search) return;
      var dati = location.hash.slice(1) + '&' + location.search.slice(1);
      var errore = /(^|&)error(_code)?=/.test(dati);
      document.getElementById('esito-ok').hidden = errore;
      document.getElementById('esito-errore').hidden = !errore;
      history.replaceState(null, '', location.pathname);
      chiudiSessione(dati);
    }
    aggiorna();
    // L'app c'è solo per Android: altrove il pulsante non aprirebbe niente
    document.getElementById('apri-app').hidden = !/Android/i.test(navigator.userAgent);
    // Un secondo link aperto nella stessa scheda cambia solo la parte dopo
    // «#»: la pagina non si ricarica, e resterebbe l'esito del primo.
    window.addEventListener('hashchange', aggiorna);
  })();
</script>
