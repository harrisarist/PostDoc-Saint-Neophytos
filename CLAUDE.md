# CLAUDE.md

Οδηγίες εργασίας για το Claude Code στο repository `PostDoc-Saint-Neophytos`.

## Ταυτότητα και έργο

Ο χρήστης είναι ο Χαράλαμπος Αριστοτέλους, μεταδιδακτορικός ερευνητής (Πανεπιστήμιο Λευκωσίας) και καθηγητής Πληροφορικής στο Γυμνάσιο Δροσίας Κύπρου. Κατέχει BSc και MSc in Information Systems, MA in Theology και PhD (Πανεπιστήμιο Λευκωσίας, 2023) με θέμα «Ο Άγιος Νεόφυτος ο Έγκλειστος και η χρήση της Αγίας Γραφής στα συγγράμματά του. Συγκριτική αποτύπωση και στατιστική ανάλυση με τη χρήση υπολογιστικής επεξεργασίας».

Τρέχουσα έρευνα, σε συνεργασία με τον Καθηγητή Χρήστο Οικονόμου:

«Υπολογιστική Συναισθηματική Ανάλυση στο έργο "Δέκα Λόγοι περὶ τῶν τοῦ Χριστοῦ ἐντολῶν" του Αγίου Νεοφύτου του Εγκλείστου μέσω Τεχνητής Νοημοσύνης»

Η έρευνα απευθύνεται σε ακαδημαϊκούς θεολόγους και ειδικούς Digital Humanities. Η διατριβή (2023) αποτελεί την ολοκληρωμένη βάση δεδομένων πάνω στην οποία χτίζει η νέα έρευνα.

## Διαίρεση εργασίας

| Claude.ai Projects | Claude Code (WSL/Ubuntu) |
|---|---|
| Σχεδιασμός TEC taxonomy | Preprocessing pipeline (PDF → CSV) |
| Prompt engineering | Εκτέλεση TEC classification |
| Μεθοδολογικές αποφάσεις | Data cleaning, validation |
| Ερμηνεία αποτελεσμάτων | Git commits, documentation |
| Ανάγνωση commentary Παπαδημητρίου | Visualizations |
| Συγγραφή ακαδημαϊκών κειμένων | Testing, debugging |

## Δεδομένα και πηγές

PDFs του Στεφανή ΔΕΝ περιλαμβάνονται στο repository (copyright). Τα αρχεία αυτά παρέχονται τοπικά από τον χρήστη.

| Αρχείο | Περιεχόμενο |
|---|---|
| `stefanis_1996_TEXT_ENTOLES.pdf` | ΚΥΡΙΟ CORPUS, πολυτονικό κείμενο, εκδ. Στεφανής 1996, σσ. 74–171 |
| `stefanis_1996_intro_print.pdf` | Εισαγωγή έντυπης έκδοσης 1996 |
| `stefanis_2018_intro_electronic.pdf` | Εισαγωγή ηλεκτρονικής έκδοσης 2018 |
| `stefanis_critical_notes.pdf` | Κριτικό υπόμνημα Στεφανή |
| `stefanis_glossary.pdf` | Γλωσσάριο Αγίου Νεοφύτου (22 σελίδες) |
| `PHDENTRIES.xlsx` | Βάση βιβλικών παραθεμάτων της διατριβής, 7.343 εγγραφές, 18 στήλες |
| `neophytos_corpus.csv` | Παραγόμενο corpus του pipeline |
| `ερευνητικο-προταγμα-νεοφυτος-v6.docx` | Τελευταία έκδοση ερευνητικής πρότασης |

### Διατριβή (GitHub)

Η διατριβή (432 σελίδες) βρίσκεται στο repository σε δύο μέρη. Το repo είναι δημόσιο, δεν χρειάζεται token.

- Part 1 (σελ. 1–216) https://raw.githubusercontent.com/harrisarist/PostDoc-Saint-Neophytos/main/docs/PHD-AGIOS-NEOFYTOS-V5-part1.pdf
- Part 2 (σελ. 217–432) https://raw.githubusercontent.com/harrisarist/PostDoc-Saint-Neophytos/main/docs/PHD-AGIOS-NEOFYTOS-V5-part2.pdf

Για κείμενο χρησιμοποίησε wget και pdfplumber. Για γραφήματα, wget και pdf2image.

### Δομή PHDENTRIES.xlsx

Sheet «Τ-ENTRIES», κύριες στήλες `ΠΔ/ΚΔ`, `Α. Γ. ΒΙΒΛΙΑ`, `AG-BOOK-ABBREVIATION`, `Α.Γ. ΛΟΓΟΣ` (κεφάλαιο), `Α.Γ. ΣΤΟΙΧΟΣ` (μπορεί να είναι εύρος, π.χ. «3-12»), `AG-LOGOS-FROM-TO`, `Α.Ν. ΒΙΒΛΙΟ`, `AN-BOOK-ABBREVIATION`, `Α.Ν. ΛΟΓΟΣ`, `Α.Ν. ΠΑΡΑΓΡ/ΣΤΟΙΧ`, `NUMBERING`.

### Ρόλοι δευτερευουσών πηγών

| Πηγή | Ρόλος |
|---|---|
| Παπαδημητρίου 2026 | Reference μόνο (commentary), ΟΧΙ corpus |
| Μολέσκη (ΑΠΘ 2014) | Θεωρητικό υπόβαθρο, θεολογία των αισθήσεων |
| Σαμαράς 2011 | Ερμηνευτικό πλαίσιο, οι Εντολές ως υπόμνημα της Επί του Όρους Ομιλίας |
| Galatariotou 1991 | Βιογραφικό και ιστορικό πλαίσιο |
| Mellas | Βάση TEC taxonomy, *Liturgy and the Emotions in Byzantium* |
| Mohammad & Turney 2013, Plutchik 1980 | Υπάρχοντα συστήματα, ανεπαρκή για πατερικά κείμενα |

## Σύστημα TEC (Theological Emotion Categories)

8 κατηγορίες, προκαταρκτικές και υποκείμενες σε αναθεώρηση μετά την επικύρωση από ειδικούς (Φάση Γ΄).

| # | Κατηγορία | Αγγλική | Βασικό περιεχόμενο |
|---|---|---|---|
| 1 | ΑΓΑΠΗ / ΦΙΛΟΣΤΟΡΓΙΑ | Love | Αγάπη προς Θεό και πλησίον, θερμή εγγύτητα |
| 2 | ΜΕΤΑΝΟΙΑ | Repentance | Πόνος για την αμαρτία |
| 3 | ΦΟΒΟΣ ΘΕΟΥ (Δέος) | Fear of God | Άγιο δέος, σεβασμός μπροστά στο θεϊκό μεγαλείο |
| 4 | ΕΛΠΙΔΑ / ΠΑΡΑΚΛΗΣΗ | Hope | Εσχατολογική παρηγοριά, βεβαιότητα σωτηρίας |
| 5 | ΚΑΤΗΓΟΡΙΑ / ΕΠΙΚΡΙΣΗ | Accusation | Αυστηρός έλεγχος της αμαρτίας |
| 6 | ΔΟΞΟΛΟΓΙΑ / ΕΥΧΑΡΙΣΤΙΑ | Doxology | Χαρά, αγαλλίαση, ύμνος |
| 7 | ΕΝΤΟΛΗ / ΥΠΟΧΡΕΩΣΗ | Commandment | Κανονιστικός και διδακτικός τόνος |
| 8 | ΕΣΧΑΤΟΛΟΓΙΑ / ΠΡΟΕΙΔΟΠΟΙΗΣΗ | Eschatology | Κρίση, αιωνιότητα, θάνατος |

Αιτιολόγηση: τα υπάρχοντα συστήματα αδυνατούν να διακρίνουν έννοιες όπως κατάνυξις, νήψις, δέος και δοξολογία. Οι κατηγορίες προέκυψαν εμπειρικά από το κείμενο, την πατερική ασκητική γραμματεία και υπάρχοντα πολυκλαδικά πλαίσια. Ο αριθμός 8 δεν είναι οριστικός. Υποψήφια νέα κατηγορία είναι η «Theological Wonder/Ékstasis», που αναδύθηκε από την ανάλυση του Λόγου Θ΄ και αναμένει την κρίση του Οικονόμου.

## Τεχνικές αποφάσεις (αποφασισμένες)

### Περιβάλλον

- Κύριο περιβάλλον το Claude Code (WSL/Ubuntu).
- GPU tasks στο Google Colab μόνο αν το fine-tuning υπερβαίνει την 1 ώρα.
- Version control στο GitHub (δημόσιο repo) https://github.com/harrisarist/PostDoc-Saint-Neophytos
- Archiving στο Zenodo. Το release v1.0.0 έχει DOI 10.5281/zenodo.24447374, και το repo περιέχει `CITATION.cff` και `.zenodo.json`.

### Αποφάσεις corpus (Φάση Α΄)

1. Segmentation: κάθε § Στεφανή αντιστοιχεί σε μία εγγραφή CSV.
2. Τα βιβλικά παραθέματα παραμένουν μέσα στο κείμενο και καταγράφονται και σε ξεχωριστή στήλη `biblical_citations`.
3. Χαμένοι Λόγοι ως placeholder εγγραφές, Λόγος Α΄ (`incomplete=True`) και Λόγος Β΄ (`incomplete=True, partial=True`).
4. Schema 14 στηλών.

### CSV schema (οριστικό)

```
id, logos, section, paragraph, text, source,
page_start, page_end, sequence, token_count,
text_hash, biblical_citations, incomplete, partial
```

### Pipeline preprocessing (7 στάδια, υλοποιημένο)

1. Text extraction (pdfplumber)
2. Source separation (μόνο το κείμενο του Νεοφύτου)
3. Encoding normalization (UTF-8, διατήρηση πολυτονικού)
4. Structure detection (Λόγοι, §§)
5. Segmentation (paragraph-level)
6. Metadata attachment
7. Quality checks (όριο 512 tokens, traceability)

### Μοντέλα και αξιολόγηση

- Pre-trained, GreekBERT και multilingual-BERT (πρώτα zero-shot και few-shot).
- Pilot ταξινόμηση με `claude-sonnet-4-6`, few-shot, 24 παραδείγματα.
- Αξιολόγηση με F1-score και Cohen's Kappa για inter-annotator agreement.

## Φάσεις έρευνας

| Φάση | Εργασία | Κατάσταση |
|---|---|---|
| Α΄ | Preprocessing corpus Στεφανή 1996 → CSV | Ολοκληρώθηκε |
| Β΄ | TEC few-shot ταξινόμηση 455 παραγράφων (pilot) | Ολοκληρώθηκε (δοκιμαστικά) |
| Γ΄ | Θεολογική επικύρωση και expert annotation, pipeline Cohen's Kappa | Pipeline έτοιμο, εκκρεμεί η κρίση του Οικονόμου (TEC-Proposals v1 και v2) και η επιστροφή εντύπων από θεολόγους |
| Δ΄ (προαιρετική) | Προσθήκη Παπαδημητρίου 2026 (πολυτονικό) | Εκκρεμεί |

Η ακολουθία των φάσεων είναι δεσμευτική: Γ΄ (επικύρωση παραδειγμάτων και κατηγοριών) → Β΄ (παραγωγική ταξινόμηση των 457 παραγράφων) → Γ΄ (gold standard και Cohen's Kappa). Κανένα παραγωγικό τρέξιμο πριν από την έγκριση του Οικονόμου.

### Ευρήματα Φάσης Α΄

- 457 παράγραφοι (Λόγοι Α΄–Ι΄), 770 βιβλικές αναφορές μετά τις διορθώσεις της βάσης (πριν 768), μέση πυκνότητα περίπου 1,68 αναφορές ανά παράγραφο.
- Πλουσιότερος ο Λόγος Η΄ (88 παράγραφοι, 185 αναφορές, πυκνότητα 2,10).
- 110 από τις 257 αναφορές Ματθαίου (42,8%) προέρχονται από Ματθ. 5–7, επιβεβαιώνοντας υπολογιστικά την πρόταση Σαμαρά (2011). Λόγος ΣΤ΄ 78%, Λόγος Ζ΄ 74%, Λόγος Η΄ μόλις 9%.
- Ο Λόγος Ε΄ «Περὶ τῶν πέντε αἰσθήσεων» είναι ο μόνος όπου οι αναφορές ΠΔ (55 μετά τις διορθώσεις, πριν 54) υπερτερούν της ΚΔ (50).

### Αποτελέσματα Φάσης Β΄ (pilot)

455 παράγραφοι, 0 errors μετά retry, διάρκεια 47 λ. 29 δ.

| Κατηγορία | Ν | % |
|---|---|---|
| ΕΝΤΟΛΗ | 163 | 35,8 |
| ΕΣΧΑΤΟΛΟΓΙΑ | 89 | 19,6 |
| ΚΑΤΗΓΟΡΙΑ | 69 | 15,2 |
| ΔΟΞΟΛΟΓΙΑ | 52 | 11,4 |
| ΕΛΠΙΔΑ | 31 | 6,8 |
| ΑΓΑΠΗ | 25 | 5,5 |
| ΜΕΤΑΝΟΙΑ | 22 | 4,8 |
| ΦΟΒΟΣ_ΘΕΟΥ | 4 | 0,9 |

Η ΦΟΒΟΣ_ΘΕΟΥ (μόλις 4 παράγραφοι) χρειάζεται ιδιαίτερη προσοχή στη Φάση Γ΄.

Scripts στο GitHub: `tec_classify.py`, `retry_tec_errors.py`, `validate_tec_results.py` (10/10 έλεγχοι), `kappa_pilot.py`.

## Θεολογικοί κίνδυνοι (να λαμβάνονται πάντα υπόψη)

1. Αναγωγισμός. Η ΤΝ μετράει γλωσσικά σήματα, όχι πνευματική εμπειρία.
2. Αναχρονισμός κατηγοριών. Οι TEC κατηγορίες είναι σύγχρονες, ενώ έννοιες όπως Φόβος Θεού, Αγάπη και Ελπίδα συχνά ταυτίζονται στην πατερική παράδοση.
3. Σιωπή του κειμένου. Ό,τι η ΤΝ διαβάζει ως «ουδέτερο» μπορεί να είναι θεολογικά πυκνό.

## Replicability standards

- Κώδικας με MIT license, docstrings, παραμετροποίηση και version-pinned `requirements.txt`.
- Unit tests με pytest (coverage >80%), σήμερα 32/32 pass.
- Commit messages με prefix `feat:`, `fix:`, `docs:`, `test:`, `refactor:`.
- Zenodo archiving με DOI για κάθε release.
- Τα PDFs του Στεφανή δεν γίνονται commit.

## Οδηγίες απαντήσεων και γραφής

- Ελληνική ορολογία για θεολογικές έννοιες (κατάνυξη, νήψις, θέωσις κ.λπ.).
- Ισορροπία μεταξύ τεχνικής ακρίβειας και θεολογικής ευαισθησίας.
- Μικτός επίσημος και καθαρευουσιάνικος τόνος, σταδιακή επιχειρηματολογία από το γενικό στο ειδικό, θερμός θεολογικός τόνος ακόμη και σε τεχνικά θέματα, αποφυγή ψυχρού τεχνοκρατικού ύφους.
- Χαρακτηριστικές φράσεις, «καταδεικνύεται», «έχει ιδιαίτερο ενδιαφέρον», «σκοπό έχει να», «επί μέρους έργα».
- Μορφοποίηση κειμένων, «—» αντικαθίσταται με «,», το «:» σε ροή πρότασης αντικαθίσταται με «,» (εκτός από DOI, URLs, αριθμούς). Γραμματοσειρά Calibri, διάστιχο 1.5, πλήρης στοίχιση (justify).

## Στόχοι δημοσίευσης

1. «A Theological Emotion Annotation System for Byzantine Patristic Texts», *Digital Scholarship in the Humanities* (Oxford).
2. «Biblical Citation Density and Emotional Rhetoric in 12th-Century Byzantine Homiletics», *Byzantine and Modern Greek Studies*.
3. Ανακοίνωση στο Digital Humanities 2026 (DH2026).

## Βιβλιογραφία NLP (MDPI, Information, Open Access)

- Sudheesh R. et al. (2023), BERT sentiment classification, accuracy 96,49%. DOI 10.3390/info14090474 (άμεση συνάφεια).
- Gorman, R. (2024), Morphosyntactic Annotation in Literary Stylometry. DOI 10.3390/info15040211 (άμεση συνάφεια).
- Mendhakar, A. (2022), Linguistic Profiling of Text Genres. DOI 10.3390/info13080357 (έμμεση συνάφεια).
- Zaman, I.-R. και Trausan-Matu, S. (2024), Linguistic Markers for Neuropsychiatric Disorders with AI. DOI 10.3390/info15030123 (έμμεση συνάφεια).
