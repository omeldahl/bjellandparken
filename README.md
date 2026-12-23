# Bjellandparken på Kvitsøy — nettside

Hugo + [Blowfish](https://blowfish.page/) tema, med [Decap CMS](https://decapcms.org/) for redigering. Alt er gratis å drifte.

## Forhåndsvisning lokalt

```sh
cd bjellandparken
../hugo-0.172/hugo server   # Hugo >= 0.169 kreves av Blowfish v3
# åpne http://localhost:1313
```

Bygg produksjon: `hugo --gc --minify` (resultat i `public/`).

## Bilder

Legg egne foto (fra meldahl.net / Google Drive) i `static/images/`, f.eks. `hero.jpg`.
Sett deretter i `config/_default/params.toml`:

```toml
defaultBackgroundImage = "images/hero.jpg"
```

og under `[homepage]`: `homepageImage = "/images/hero.jpg"`.
Nyhetsbilder kan lastes opp via Decap CMS (havner i `static/images/`).

## Gratis publisering — alternativ A: Netlify (anbefalt med Decap CMS)

1. Legg prosjektet i et GitHub-repo (temaet er submodule: `git submodule add https://github.com/nunocoracao/blowfish.git themes/blowfish`).
2. På [netlify.com](https://www.netlify.com): *Add new site → Import an existing project* → velg repoet. `netlify.toml` setter byggkommando og Hugo-versjon automatisk.
3. Aktiver **Identity** (Site settings → Identity → Enable) og **Git Gateway** (Identity → Services). Inviter deg selv som bruker.
4. Rediger innhold på `https://DITT-NETTSTED.netlify.app/admin/`.
5. Eget domene: Site settings → Domain management → Add custom domain (f.eks. bjellandparken.no, kjøpes hos en registrar). Oppdater `baseURL` i `config/_default/hugo.toml`.

## Gratis publisering — alternativ B: GitHub Pages

1. Legg prosjektet i et GitHub-repo med temaet som submodule.
2. Repo → Settings → Pages → Source: **GitHub Actions**. Workflowen i `.github/workflows/hugo.yaml` bygger og publiserer ved hver push til `main`.
3. Decap CMS: bytt backend i `static/admin/config.yml` til `github` (se kommentar i filen).
4. Eget domene: Settings → Pages → Custom domain + DNS hos registrar. Oppdater `baseURL`.

## Innhold

- Sider: `content/_index.md`, `content/om.md`, `content/besok.md`, `content/kontakt.md`
- Nyheter: `content/nyheter/*.md` (én fil per sak, dato i filnavnet)
- Meny/farger: `config/_default/menus.nb.toml`, `config/_default/params.toml` (fargeskjema: ocean)
