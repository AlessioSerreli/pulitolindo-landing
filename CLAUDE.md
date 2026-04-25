# Pulitolindo — Landing Page

## Descrizione
Landing page ad alta conversione per **Lavanderia e Stireria Pulitolindo**, attività storica nel centro di Torino (Via della Misericordia, 4d — 10122 TO).

Obiettivo: portare nuovi clienti al punto vendita fisico e aumentare le richieste di ritiro a domicilio.

---

## Stack tecnologico
- **Frontend**: HTML5, CSS3 (custom, no framework), JavaScript vanilla
- **Backend**: non ancora implementato (placeholder nella cartella `/backend`)
- **Hosting**: da definire (consigliato: Netlify o Vercel per deploy statico rapido)

---

## Struttura cartelle

```
pulitolindo-landing/
├── frontend/
│   ├── index.html          ← landing page completa (single-file)
│   └── assets/
│       └── images/         ← immagini future
├── backend/                ← placeholder per form handling, email, ecc.
└── CLAUDE.md
```

---

## Sezioni della landing page

| Sezione           | Stato       |
|-------------------|-------------|
| Navbar sticky     | ✅ Completato |
| Hero              | ✅ Completato |
| Proof bar         | ✅ Completato |
| Problema          | ✅ Completato |
| Soluzione         | ✅ Completato |
| Benefici (6 card) | ✅ Completato |
| Testimonianze     | ✅ Completato |
| Come funziona     | ✅ Completato |
| Obiezioni         | ✅ Completato |
| Servizi inclusi   | ✅ Completato |
| CTA finale        | ✅ Completato |
| FAQ accordion     | ✅ Completato |
| Footer            | ✅ Completato |

---

## Decisioni architetturali
- Single-file HTML per semplicità di deploy e modifica
- CSS custom con variabili CSS (no Tailwind/Bootstrap): più leggero e controllabile
- Font: Inter via Google Fonts
- JavaScript vanilla (solo FAQ accordion + smooth scroll) — nessuna dipendenza
- Design responsive mobile-first (breakpoint a 768px)
- Palette: blu navy (#1e3a8a) + azzurro (#3b82f6) + bianco — evoca pulizia e fiducia

---

## Dati cliente
- **Nome attività**: Lavanderia e Stireria Pulitolindo
- **Indirizzo**: Via della Misericordia, 4d — 10122 Torino
- **Operativa dal**: ~2005 (20+ anni)
- **Valutazione**: 4,6/5 su 36 recensioni
- **Orari**: Lun–Ven 08:30–13:00 / 15:00–19:30 · Sab 08:30–13:00 · Dom chiuso
- **Servizi**: lavanderia, stireria, self-service, ritiro e consegna a domicilio

---

## Da completare prima del go-live
- [ ] Inserire numero di telefono reale (cerca `+39XXXXXXXXXX`)
- [ ] Aggiungere eventuali foto reali del negozio/staff
- [ ] Configurare Google Analytics / Meta Pixel
- [ ] Scegliere hosting e configurare dominio
- [ ] Implementare backend per form di contatto (opzionale)
- [ ] Sostituire testimonianze simulate con recensioni reali dei clienti

---

## Ultimo avanzamento
Landing page completa generata il 25/04/2026. Struttura GitHub impostata.

## Prossimi step
1. Inserire numero di telefono reale
2. Deploy su Netlify/Vercel
3. Eventuale backend per form di contatto (Node.js + Resend/SendGrid)
