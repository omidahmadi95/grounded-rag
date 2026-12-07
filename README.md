# grounded-rag

> **Status: geplant.** Dieses Repository steht, der Code folgt. Hier ist festgehalten, was gebaut wird und woran es gemessen wird.

Ein Retrieval-Augmented-Generation-System, das Fragen zu einer echten, öffentlichen Dokumentensammlung beantwortet – **mit Quellenangabe in jeder Antwort und einer messbaren Evaluation**.

## Ziel

Nicht „ein LLM an eine Vektordatenbank anschliessen“, sondern zeigen, ob und wie gut es funktioniert:

- Antworten nennen die Textstellen, auf die sie sich stützen.
- Ohne passende Quelle sagt das System, dass es nichts gefunden hat.
- Ein festes Fragenset misst Retrieval und Antwortqualität bei jeder Änderung.

## Umfang (v1)

| Baustein | Inhalt |
|---|---|
| Daten | öffentliche Dokumente, keine privaten Daten |
| Ingest | Parsen, Chunking, Embeddings, Index |
| Retrieval | Vektorsuche, optional hybrid mit Stichwortsuche und Re-Ranking |
| Antwort | LLM mit Quellenangaben, „keine Antwort“ bei fehlendem Beleg |
| Evaluation | Fragenset mit erwarteten Quellen; Recall@k, MRR, Belegtreue der Antworten |
| Betrieb | Docker, Deployment auf eigenem Linux-Server |

## Definition of Done (v1)

- [ ] Ingest einer Dokumentensammlung reproduzierbar per Befehl
- [ ] API-Endpunkt: Frage → Antwort + Quellen
- [ ] Evaluationslauf mit veröffentlichten Kennzahlen im README
- [ ] Tests für Chunking, Retrieval und Antwortformat
- [ ] Docker-Image und Deployment-Anleitung
- [ ] Case Study auf [omidahmadi.ch](https://omidahmadi.ch)

## Autor

Omid Ahmadi · [omidahmadi.ch](https://omidahmadi.ch)
