# Ratio — Architettura Funnel v2.1

Documento interno LD Group. Mappa strategica del lifecycle completo: acquisizione, trial, segmentazione comportamentale, conversione, upsell, referral, retention e win-back.

## Pricing (aggiornato aprile 2026)

| Piano | Prezzo | Note |
|-------|--------|------|
| Trial | €50 / 3 giorni | Accesso completo, zona a scelta |
| Mensile | €350/mese | Sblocca 1 zona (Nord / Centro / Sud) |
| Annuale Smart | €2.600/anno (€217/mese) | Floor price — mai sotto |
| Annuale Pro | €2.999/anno (€250/mese) | Floor price — mai sotto |

Upsell geografico: zona singola → Italia completa.

## Copertura geografica — 3 zone + Italia

- **Nord** — Valle d'Aosta, Piemonte, Liguria, Lombardia, Trentino, Veneto, FVG, Emilia Romagna
- **Centro** — Toscana, Marche, Umbria, Lazio, Abruzzo, Sardegna
- **Sud** — Sicilia, Molise, Campania, Puglia, Basilicata, Calabria

## Contenuto — 10 sezioni

- **Panoramica** — visione d'insieme del sistema lifecycle completo
- **Acquisizione Lead** — Meta Ads (5 varianti), outreach organico, flusso completo
- **Funnel Waitlist** — pre-lancio, nurturing, sequenza outreach diretto
- **Funnel Trial → Paid** — checkout Stripe, le 72 ore decisive, automazioni
- **Segmentazione Comportamentale** — 3 bucket (Attivo/Tiepido/Fantasma), matrice canale×bucket
- **Sequenza Email** — 27 template (9 × 3 zone), tono customer care → commercial, 1 solo campo dinamico [NOME]
- **Piani & Pricing** — architettura decoy a 4 livelli (Trial, Mensile, Annuale Smart, Annuale Pro)
- **Upsell & Bonus** — Report Storico 30 giorni come referral bonus (zero costo marginale)
- **Referral & Community** — referral via email reply (no codici), B2B agenti, ambassador program
- **Retention & Win-Back** — onboarding abbonato, upgrade mensile→annuale, pausa anti-churn, nurturing long game

## Novità v2.1 rispetto a v2.0

- Pricing aggiornato: Mensile €350, Smart €2.600/anno, Pro €2.999/anno con floor price fissi
- Modello geografico a 3 zone operative (Nord/Centro/Sud) + pacchetto Italia
- Referral semplificato: bonus = Report Storico 30 giorni (zero costo marginale, zero infrastruttura codici)
- Sequenza email a 9 email per zona (rimossa email Street Price — già coperta dalla classifica)
- Unico campo dinamico nelle email: [NOME] — tutto il resto è testo fisso o vago

## Deploy

Progetto statico. Un file HTML. Compatibile con Vercel, Netlify, GitHub Pages.

```bash
# Deploy su Vercel via CLI
npx vercel --prod
```

---

*Documento riservato — LD Group / Ratio · Aprile 2026*
