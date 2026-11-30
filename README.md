# DemetraBox

**Grow-box da cucina, compatta e automatizzata, per erbe aromatiche e piccole solanacee.**
*EN: a compact, automated kitchen grow-box. Early prototype, work in progress.*

Parte del progetto **GreenAlchemyLab**, un laboratorio di agronomia, biotecnologie low-cost e automazione.

> ⚠️ **Stato: prototipo da banco.** Non è un prodotto in vendita e non è certificato (nessuna marcatura CE). Questa pagina racconta il progetto: non contiene istruzioni di costruzione.

## L'idea

Una box in legno da circa 0,2 m³, pensata per stare in cucina e non sembrare un progetto da garage. L'obiettivo è che le piante crescano bene con il minimo intervento: luce, aria e (in futuro) acqua gestite da un'elettronica semplice e affidabile.

Vincolo di progetto: **costo minimo**. Niente lampade commerciali di fascia alta, ma componenti sfusi, parti stampate in 3D e riuso di ciò che già esiste.

## Cosa c'è dentro

- **Luce**: barre LED a basso costo, recuperate e riorganizzate in più canali dimmerabili in modo indipendente. Si possono regolare spettro e intensità in base alla coltura, con rampe di alba e tramonto.
- **Aria**: ventilazione filtrata con ricircolo interno a bassa velocità, per piante più robuste e per controllare temperatura e umidità.
- **Controllo**: microcontrollore ESP32 con stati sicuri in caso di guasto. La box continua a funzionare anche se perde la rete, il telefono o il display.
- **Interfaccia**: web app locale, che funziona anche senza router, e un piccolo display touch.
- **Parti stampate in 3D**: supporti, cappucci e contenitori disegnati su misura.
- **Sicurezza**: l'alimentazione di rete resta sempre fuori dalla box. Dentro ci sono solo bassa tensione, sensori e ventole.

## Come lavoro

- Ogni numero nella documentazione porta una **etichetta di provenienza** (dato del costruttore, calcolato, misurato a banco, da verificare). Un dato senza etichetta è considerato un difetto.
- Prima si misura, poi si decide. Molte scelte sono state corrette dopo le prove a banco.
- Approccio a fasi: prototipo funzionante spendendo il meno possibile, poi eventuale versione rifinita.

## Stato

| Area | Stato |
|---|---|
| Box e struttura | ✅ Costruita |
| Illuminazione | ✅ Cablata e misurata |
| Alimentazione | 🟡 In messa in servizio |
| Ventilazione | 🟡 In montaggio |
| Firmware di controllo | 🔴 Agli inizi |
| Sensori ambientali | 🔴 Da integrare |
| Interfaccia web e display | ⚪ Pianificata |
| Irrigazione automatica | ⏸️ Sospesa |

## Cosa verrà dopo

Messa in servizio completa, controllo automatico di luce e ventilazione, interfaccia locale e display, poi prove di lunga durata. Condividerò risultati e misure man mano che arrivano.

## Note

- Il progetto è mantenuto da una persona sola e non offre supporto per costruzioni di terzi.
- Il prototipo usa un alimentatore a tensione di rete: non è pensato per essere replicato senza competenze elettriche.

## Licenza e diritti

© 2026 GreenAlchemyLab. **Tutti i diritti riservati.** Il contenuto di questa pagina non è concesso in licenza per la riproduzione commerciale. I nomi **DemetraBox** e **GreenAlchemyLab** sono marchi del progetto.

## Contatti

Instagram: _@tuo_handle_ · Email: _tua@email_
