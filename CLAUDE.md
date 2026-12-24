# Profil GitHub (seba-dvd)

## Scop
README-ul afișat pe https://github.com/seba-dvd, în engleză, pentru recrutori: David caută un internship sau un post de junior în securitate cibernetică.
„Gata” = fiecare afirmație se poate verifica în cod sau pe portofoliu, iar proiectele de securitate sunt primele.

## Decizii (cu data și cine a decis)
- 2026-12-24 — Licența (Multi-Tool Pentesting Platform) e proiectul principal, cu link spre repo (David)
- 2026-12-24 — Repo-ul licenței rămâne privat până la susținere (2027), conform documentației lui; badge-ul spune asta, iar pagina publică e cea din portofoliu (Claude, neobiectat)
- 2026-12-24 — Straja e prima în grila „Top projects”; NutriTrack (privat) trimite la portofoliu, nu la un 404 (Claude, neobiectat)
- 2026-12-24 — Contact prin portofoliu, CV și LinkedIn; adresa de e-mail nu e scrisă în README (Claude, neobiectat)
- 2026-12-24 — VaultCore apare cu topologia în README, fără link: repo-ul e privat (David a cerut să fie arătat; forma: Claude)
- 2026-12-24 — ContactBook rămâne în „More repositories”: contactele din repo sunt fictive (confirmat de David)

## Mediu de lucru
- Nu există build sau teste: un singur fișier, `README.md`, randat de GitHub.
- `main` = ce se vede pe profil. Se lucrează pe ramură și se verifică previzualizarea ramurii pe GitHub înainte de merge.
- Imagini externe: capsule-render (bannere), shields.io (badge-uri), skillicons.dev, github-readme-stats, readme-typing-svg, streak-stats, komarev.

## Structura repo-ului
- `README.md` — profilul
- `assets/vaultcore-topology.jpg` — captura topologiei VaultCore (nume și adrese fictive)
- `profile-3d-contrib/` — grafice generate zilnic; nu se editează de mână
- `.github/workflows/profile-3d.yml` — le regenerează la 03:00 UTC și face commit pe `main`
- `docs/jurnal.md` — jurnalul sesiunilor

## Cifre de referință
- 291 de teste ale licenței, fără hardware, trecute (măsurat 2026-12-24, `pytest -m "not hw"`, Python 3.13). În README: „290+”.
- NutriTrack: 262 de alimente, 58 de exerciții (din README-ul lui).

## Capcane cunoscute
- capsule-render: `&` (`%26`) în `text` sau `desc` strică imaginea. Se scrie „and”.
- Un tabel pus în alt tabel depășește lățimea paginii; blocul licenței folosește un singur tabel simplu.
- Repo-ul e public: aici și în jurnal nu se scriu date personale sau detalii din repo-urile private.
- Bot-ul face commit zilnic pe `main`: `git fetch` înainte de orice merge.

## Unde am rămas
README-ul e la zi: stările corespund cu ce s-a testat, iar pagina e verificată pe desktop și mobil (tema luminoasă).
La fiecare schimbare importantă într-un proiect, se actualizează:
- tabelul „Tested so far” al licenței, după noi teste pe hardware;
- „Working / Next” la Live Auction App, când intră licitarea live în `main`;
- Straja, după merge-ul PR-ului cu detectarea atacurilor;
- badge-ul „private until the defence”, după susținere (comentariu în README).
Neverificat: tema întunecată.
