# iss-facility-services-international-srl-python-scraper

Scraper Python pentru joburile **ISS FACILITY SERVICES INTERNATIONAL S.R.L.** (CIF `29489119`), pentru [peviitor.ro](https://peviitor.ro).

## Sursă

[Sursa este profilul public Publi24 al firmei](https://www.publi24.ro/public-user-profile-780c6c757f6c64). Fiecare anunț conține un bloc JSON-LD `JobPosting` cu `hiringOrganization` = exact această entitate.

Verificări făcute înainte de scraper:

- `GET https://api.peviitor.ro/v1/firme/company/?cif=29489119` → firmă activă, fără `scraperFile`;
- `GET https://api.peviitor.ro/v1/search/?company=ISS%20FACILITY%20SERVICES%20INTERNATIONAL%20S.R.L.&page=1&rows=100` → 404, deci **0 joburi** deja în peviitor (nu se dublează nimic);
- ANOFM (`employer_tax_code=29489119`) → 0 anunțuri;
- portalul grupului `https://jobs.issworld.com/search/?locationsearch=Romania` → HTML verificat, 0 joburi pentru România;
- niciun scraper existent în `D:\IT\PEVIITOR\SCRAPERE` nu vizează Publi24 / romjob / acest CIF.

## Ce citește

- numai paginile HTML publice ale anunțurilor, prin `GET` simplu;
- numai câmpurile JSON-LD `JobPosting`: `title`, `datePosted`, `validThrough`, `hiringOrganization`, `jobLocation`;
- **nu** citește telefonul, mesajele, CV-urile sau utilizatorul care a publicat anunțul (GDPR — niciun dat personal nu e colectat sau salvat).

Filtrări:

- anunțul e păstrat doar dacă angajatorul normalizat din JSON-LD coincide cu `ISS FACILITY SERVICES INTERNATIONAL S.R.L.` (profilul mai poate conține anunțuri ale altor firme);
- se păstrează numai joburile cu `datePosted` în ultimele **180 de zile** și neexpirate (`validThrough`);
- localitatea e mapată la forma din registrul ANAF (`Sector 1` + `Bucuresti` → `București`).

## Rulare

```bash
python scraper.py            # dry-run implicit, nu trimite nimic
python scraper.py --upload   # trimite joburile către API-ul peviitor
python -m unittest discover -s tests -v
```

Implicit e **dry-run**: scraperul afișează JSON-ul ce ar fi trimis, dar nu face `POST`. Uploadul se face doar cu `--upload`.

## Detalii tehnice

- Python 3, doar biblioteca standard (`urllib`, `re`, `json`, `datetime`);
- Publi24 are newline-uri reale în câmpul `description` din JSON-LD, deci parsarea folosește `json.loads(..., strict=False)`;
- URL-urile anunțurilor sunt extrase din profil, cu o listă `KNOWN_AD_URLS` ca rezervă dacă profilul își schimbă structura;
- `--upload` trimite către `https://api.peviitor.ro/v1/scraper/jobs/upload/`.
