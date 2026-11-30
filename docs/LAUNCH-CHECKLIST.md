# Scrubiqo — Launch checklist

Τα βήματα που γίνονται στο Shopify admin (δεν μπορούν να γίνουν από το repo).

## 1. Theme
- [ ] Online Store → Themes → Add theme → Connect from GitHub → `kostmarga/Scrubiqo`, branch `main`
- [ ] Δες το theme στο Customize (αρχική, προϊόν, header, footer)

## 2. Προϊόν
- [ ] Products → Add product: τίτλος `Scrubiqo – Ασύρματη Ηλεκτρική Βούρτσα Καθαρισμού με 6 Κεφαλές`
- [ ] Περιγραφή από `docs/content/product-description.html` (συμπλήρωσε τα `[...]`)
- [ ] Τιμή **€29,90**, φωτογραφίες από `assets/scrubiqo-*.jpg`
- [ ] Αρχική σελίδα → section "Scrubiqo landing" → διάλεξε το προϊόν

## 3. Τιμή USD
- [ ] Settings → Markets: αγορά ΗΠΑ με νόμισμα USD
- [ ] Σταθερή τιμή USD στο προϊόν (περίπου $34,90 — έλεγξε την ισοτιμία της ημέρας)

## 4. Σελίδες
- [ ] Pages: "Σχετικά με εμάς" (`docs/content/about.html`)
- [ ] Pages: "Επικοινωνία" με template `contact` (`docs/content/contact.html`)
- [ ] Content → Menus → footer: πρόσθεσε τις σελίδες και τις πολιτικές

## 5. Πολιτικές & νομικά
- [ ] Settings → Policies: Create from template (επιστροφές, αποστολή, όροι, απόρρητο) και προσαρμογή
- [ ] Στοιχεία επιχείρησης (επωνυμία, διεύθυνση, email) σύμφωνα με τη νομοθεσία ΕΕ

## 6. Αποστολή, πληρωμές, domain
- [ ] Settings → Shipping and delivery
- [ ] Settings → Payments (και δοκιμαστική παραγγελία)
- [ ] Domain και αφαίρεση κωδικού προστασίας (storefront password)

## 7. Συμπλήρωσε τα "ΣΥΜΠΛΗΡΩΣΕ"
- [ ] FAQ στην αρχική και στη σελίδα προϊόντος (αδιαβροχία, μπαταρία, παράδοση, επιστροφές)
- [ ] Tab "Αποστολή & επιστροφές" στο προϊόν
- [ ] Logo στο Header (Theme Editor)
