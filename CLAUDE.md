# Profil GitHub (seba-dvd)

## Scop
README-ul afișat pe https://github.com/seba-dvd, în engleză, pentru recrutori: David caută un internship sau un post de junior în securitate cibernetică.
„Gata” = fiecare afirmație se poate verifica în cod sau pe portofoliu, iar proiectele de securitate sunt primele.

## Decizii (cu data și cine a decis)
- 2026-12-24 — Licența (Multi-Tool Pentesting Platform) e proiectul principal, cu link spre repo (David)
- 2026-12-24 — Repo-ul licenței rămâne privat până la susținere (2027), conform documentației lui; badge-ul spune asta, iar pagina publică e cea din portofoliu (Claude, neobiectat)
- 2026-12-24 — Straja e prima în grila „Top projects”; NutriTrack (privat) trimite la portofoliu, nu la un 404 (Claude, neobiectat)
- 2026-12-24 — Contact prin portofoliu, CV și LinkedIn; adresa de e-mail nu e scrisă în README (Claude, neobiectat)

## Mediu de lucru
- Nu există build sau teste: un singur fișier, `README.md`, randat de GitHub.
- `main` = ce se vede pe profil. Se lucrează pe ramură și se verifică previzualizarea ramurii pe GitHub înainte de merge.
- Imagini externe: capsule-render (bannere), shields.io (badge-uri), skillicons.dev, github-readme-stats, readme-typing-svg, streak-stats, komarev.

## Structura repo-ului
- `README.md` — profilul
- `profile-3d-contrib/` — grafice generate zilnic; nu se editează de mână
- `.github/workflows/profile-3d.yml` — le regenerează la 03:00 UTC și face commit pe `main`
- `docs/jurnal.md` — jurnalul sesiunilor

## Cifre de referință
- 291 de teste ale licenței, fără hardware, trecute (măsurat 2026-12-24, commit 4d10ab2, `pytest -m "not hw"`, Python 3.13). În README: „290+”.
- NutriTrack: 262 de alimente, 58 de exerciții (din README-ul lui).

## Capcane cunoscute
- capsule-render: `&` (`%26`) în `text` sau `desc` strică imaginea. Se scrie „and”.
- Un tabel pus în alt tabel depășește lățimea paginii; blocul licenței folosește un singur tabel simplu.
- Repo-ul e public: aici și în jurnal nu se scriu date personale sau detalii din repo-urile private.
- Bot-ul face commit zilnic pe `main`: `git fetch` înainte de orice merge.

## Unde am rămas
README-ul nou e pe `main` din 2026-12-24 (8f7e94b).
De corectat, în ordine:
1. Live Auction App: textul prezintă ca gata licitarea live, anti-sniping și închiderea automată; pe `main` (f926537) sunt neimplementate. Badge „in progress” și separare între ce merge și ce e planificat.
2. Tabelul licenței: starea Wi-Fi și BLE de aliniat cu testele pe hardware (de confirmat cu jurnalul licenței); la Sub-GHz testul a acoperit doar cod fix.
3. Acțiunile din workflow fixate pe SHA, nu pe tag.
4. Verificare pe mobil și în tema întunecată.

După susținere: badge-ul „private until the defence” se schimbă (comentariu în README).
