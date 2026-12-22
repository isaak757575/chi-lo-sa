**Stato avanzamento:** Lezione 3 — Diagramma delle classi
# Documentazione del Progetto: Matter Simulator 3D — Physics Engine 2.0

> **Come compilare questo template:** inserisci solo `{{DA COMPILARE: Nome e Cognome}}` e `{{DA COMPILARE: Classe}}`. Il resto del documento è già impostato come base per le prossime esercitazioni.

**Autore:** `{{DA COMPILARE: Nome e Cognome}}`
**Classe:** `{{DA COMPILARE: Classe}}`
**Stato avanzamento:** Lezione 1 — Analisi iniziale

---

## 1. Descrizione del Dominio e Obiettivi

Il sistema è un simulatore multifisico tridimensionale interattivo eseguito nel browser tramite accelerazione hardware GPU (WebGL2 e Three.js). Consente di osservare e manipolare in tempo reale un volume di materia composto da decine di migliaia di particelle, esplorando transizioni di fase (solido, gel elastico, liquido), fluidodinamica, deformazioni plastiche e scambio termico.

- **Contesto:** Simulazione fisica 3D in tempo reale tramite architettura GPGPU (shader GLSL) e interfaccia web interattiva.
- **Obiettivo principale:** Permettere la manipolazione diretta della materia (scavo, riscaldamento, raffreddamento, impulsi) e la modifica dinamica dei parametri fisici e termodinamici mantenendo alte prestazioni.

---

## 2. Requisiti del Sistema

### 2.1 Requisiti Funzionali (RF)

| ID | Requisito | Priorità |
| :--- | :--- | :--- |
| RF-01 | Configurare i parametri fisici e termodinamici (densità, temperatura, viscosità, rigidità, plasticità e gravità) | Alta |
| RF-02 | Interagire in tempo reale con il blocco 3D tramite strumenti di scultura (scavo, calore, freddo, onda d'urto) | Alta |
| RF-03 | Modificare la risoluzione del sistema particellare (da 27.000 a oltre 150.000 particelle) | Media |
| RF-04 | Gestire lo stato della simulazione tramite comandi rapidi (pausa, ricomposizione cubo, ripristino completo, test caduta) | Media |

### 2.2 Requisiti Non Funzionali (RNF)

| ID | Categoria | Requisito |
| :--- | :--- | :--- |
| RNF-01 | Prestazioni | Esecuzione fluida a 60 FPS tramite calcolo parallelo su GPU (Ping-Pong Render Target e griglia voxel 3D) |
| RNF-02 | Usabilità | Pannello HUD chiaro e reattivo con indicatori in tempo reale (FPS, particelle attive, stato di fase) e controlli orbitali intuitivi |
| RNF-03 | Portabilità | Esecuzione diretta su qualsiasi browser moderno con supporto WebGL2 senza installazione di software esterni |

---

## 3. Diagramma dei Casi d'Uso
*(Da completare nella Lezione 2 con Mermaid)*

---

## 4. Diagramma delle Classi
## 4. Diagramma delle Classi

```mermaid
classDiagram
    direction LR

    class UtenteBiblioteca {
        -idUtente : String
        -nome : String
        -cognome : String
        -email : String
        +getNominativo() String
    }

    class Studente {
        -matricola : String
        -classe : String
        +getMaxPrestiti() int
    }

    class Docente {
        -dipartimento : String
        +getMaxPrestiti() int
    }

    class Libro {
        -isbn : String
        -titolo : String
        -autore : String
        -annoPubblicazione : int
        +getScheda() String
    }

    class CopiaLibro {
        -codiceInventario : String
        -stato : String
        +isDisponibile() boolean
        +aggiornaStato(nuovoStato) void
    }

    class Prestito {
        -idPrestito : String
        -dataInizio : Date
        -dataScadenza : Date
        -dataRestituzione : Date
        +isInRitardo() boolean
        +registraRestituzione(data) void
    }

    class Bibliotecario {
        -idOperatore : String
        -nome : String
        +registraPrestito(utente, copia) Prestito
        +registraRestituzione(prestito) void
    }

    UtenteBiblioteca <|-- Studente : eredita
    UtenteBiblioteca <|-- Docente : eredita
    Libro "1" *-- "1..*" CopiaLibro : possiede
    UtenteBiblioteca "1" --> "0..*" Prestito : richiede
    CopiaLibro "1" --> "0..*" Prestito : oggetto di
    Bibliotecario "1" --> "0..*" Prestito : gestisce

---

## 5. Diagramma di Sequenza
*(Da completare nella Lezione 4 con Mermaid)*

---

## 6. Diagrammi di Componente e Deployment
*(Da completare nella Lezione 5 con Mermaid)*
