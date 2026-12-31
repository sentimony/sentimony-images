# Agent Context for Sentimony Images

## Communication
- **Language**: Ukrainian (українська мова)
- **Update this file**: `AGENTS.md` holds the context for every agent; `CLAUDE.md` is a one-line `@AGENTS.md` import - edit AGENTS.md, never duplicate into CLAUDE.md. Always update it when new context is discovered or tasks are completed. **Keep it ≤128 lines** - trim stale notes when adding new ones.
- §1 The tracked `.codex/config.toml` sets `project_doc_max_bytes = 65536`, the Codex limit for the instruction chain from the root to the working directory (not per file); Codex reads it only in a trusted project
- **Thinking process**: User appreciates detailed analysis and thinking process - share insights when working on complex tasks.
- §2 In replies to the user, give every mention of an issue, pull request or merge request as a Markdown link to it (`[#247](https://github.com/<owner>/<repo>/pull/247)`, from another repository `[<owner>/<repo>#66](...)`), in lists and tables too: the Claude Code terminal makes a link clickable, and a bare number is not

## Workflow
- **Branches**: default branch is `main` (GitHub default + `origin/HEAD`). 2026-08-11 cleanup: `master` deleted (fully merged) plus five abandoned experiments (`Experiment-1`, `shadcn-overlays-and-lightbox`, `task4/A`, `task4/B`, `migrate-vite` - og-optimizer, reverse sort, shadcn/Reka UI). Netlify production branch switched to `main` too. Gotcha: `netlify api updateSite` silently ignores a partial `build_settings.repo_branch` and 422s on a partial `repo` - send the whole `repo` object (provider/repo_type/repo_url/repo_path/installation_id/cmd/dir) with only the branch changed
- §3 One task, one worktree: make a new branch only together with its worktree from the fresh `origin/main` (`git fetch origin`, then `git worktree add --no-track -b <branch> <path> refs/remotes/origin/main`). The main checkout (the first path of `git worktree list`) always stays on the fresh `main`: make no branch and do no task in it. Update it (`git merge --ff-only refs/remotes/origin/main`) only when it has no uncommitted changes. Do not switch a worktree to `main`: a branch checked out in a worktree blocks `git switch main` in the main checkout.
- The signs §1-§9 are permanent identifiers of the rules, not their order in this document. §4 covers only the local checkout and branch: the limits on commits, pushes and tags hold after a squash too.
- §4 After a squash merge bring the main checkout to the fresh `main` (`git fetch origin`, on another branch also `git switch main`, then `git merge --ff-only refs/remotes/origin/main`), remove the worktree of the merged branch (`git worktree remove <path>`; it deletes the ignored files in it without a message: first copy to the main checkout those whose content no command can bring back (a filled `.env/` file, say), overwrite nothing there, and when a file there differs or a copy fails, keep the worktree and report it) and delete the merged local branch with `git branch -D <branch>`: Git does not see a squashed branch as merged, so `git branch -d` may refuse it. Leave a main checkout with uncommitted changes, or on the branch of another open PR, as it is and report it. Remove the worktree and the branch only when both checks hold: `git rev-parse --verify refs/heads/<branch>` prints the merged head of the PR (`gh pr view <n> --json headRefOid`), and merging the branch into `origin/main` would change nothing: `git merge-tree --write-tree refs/remotes/origin/main refs/heads/<branch>` succeeds and prints the same tree as `git rev-parse --verify "refs/remotes/origin/main^{tree}"`. On an error or a difference keep both and tell the user which check failed.
- §6 Name a new branch `YYMMDDtHHMM-dev-session` by the current local date and time (a lowercase `t`, `date +%y%m%dt%H%M`), without a topic or a version number.
- §7 Uncommitted changes you did not make (the user's or another session's) are valid: work on top of them, do not revert them, and do not include them in your commits unless asked.
- §8 The user's personal preferences are in the gitignored `AGENTS.local.md` beside this file: when it exists, read it before the first reply. In a worktree without it, read the one in the main checkout (the first path of `git worktree list`). Where the two files disagree, this one wins. @AGENTS.local.md
- §9 Before a commit, merge or PR open the skill `git-gotchas`; before a shell script or a scripted text edit, `shell-gotchas`; before running a subagent or an agent CLI, and before writing a brief for one, `agent-cli-gotchas`; before editing a workflow, `actions-gotchas`. When the one you need is not installed, name it in one line of
  the final reply and go on without it.

## Project Overview
This is a **Digital Keeper** project for **Sentimony Records** - a Ukrainian psychedelic music label founded in 2007.

### Related Projects
- **sentimony-images** (this repo): Vue 3 + Vite SPA storing release/artist/event/playlist/video/background/SVG images
- **sentimony-nuxt**: Main website; catalog source of truth `server/data/sentimony-db.yml` (сусідній `sentimony-db-export.json` - gitignored build-артефакт, не читати)

## Commands
Node `24.15.0` (`nvm use`), npm ≥ 11.12.0 (`engines` у package.json).
```bash
npm install
npm run setup    # Create agent skill directories and empty env files, turn off Claude Code attribution, install the commit-msg hook; runs before npm install
npm run skills   # Install/update the controlled agent skill set (also runs automatically after npm install)
npm run dev      # Vite dev server (http://localhost:5173; no --host - додай сам для доступу з LAN)
npm run clean    # skillio rm + rm -rf node_modules (повне перевстановлення: clean -> install)
npm run build    # Production build -> dist/
npm run preview  # Preview the production build
npm run deploy:stage   # Deploy preview (Netlify alias: stage)
npm run deploy:prod    # Deploy to production
npm run check:images  # Звірка img-папок з конфігами; у TTY пропонує [y/N] запустити fix:configs (авто-запуск після банера dev-сервера - плагін checkImages у vite.config.ts, там замість prompt хоткей f)
npm run fix:configs   # Виправлення конфігів (вставки + переміщення за хронологією) з підтвердженням; --yes пропускає prompt
npm run typecheck     # vue-tsc --noEmit: Vue app (SFC + app/vite.config) через сумісний TypeScript 6 API
npm run typecheck:ts7 # Native TypeScript 7: netlify. CI запускає обидві typecheck-команди; спільний base: strict + noUncheckedIndexedAccess/noFallthroughCasesInSwitch/noImplicitOverride/exactOptionalPropertyTypes; scripts/*.mjs не типізуються (checkJs вимкнено)
npm run check:svg     # Монохромні SVG без fill="currentColor" (svg-icons + svg-images); пропонує виправити, --yes пропускає prompt
npm run test:pages    # Playwright smoke: кожен роут із router.ts вантажиться (HTTP<400, без console.error/pageerror, h1 відрендерився). Стартує vite preview сам; треба npm run build перед цим. BASE_URL - тест уже запущеного сервера
```
Deploy auth: токен у `.env/.env.local` (`NETLIFY_AUTH_TOKEN`); dotenv-cli + netlify-cli тягнуться через `npx -y` (без devDep) і підхоплюють токен автоматично - просто `npm run deploy:stage`.

§5 `scripts/skills.sh` runs as `postinstall`. Its `skl-x update` and the two `ls` lines at the end are network calls under `set -e`, so a failed call stops the install; this is accepted, and the install is rerun. CI skips the script in `npm ci` and runs it once in its own step.

## check-images / fix-configs (scripts/)
- Конфіги картинок живуть у `app/data/*.ts` (по одному на сторінку, `export const xxxImages = [...]`); сторінки їх імпортують. Коментарі-дати та групи-релізи в artist-images.ts - кураторські дані, зберігати
- `check-images.mjs` звіряє `public/assets/img/<folder>/` з `app/data/*.ts`: файл без запису в конфігу, запис без файла, дублікати, `_th` без пари `_xl` і навпаки, застарілі коментарі-дати releases (дата/UNRELEASED проти каталогу), порушення хронології (releases + artists). Мовчить коли все чисто. Сам нічого не пише: у TTY після звіту питає `[y/N]` і делегує `fix-configs.mjs --yes` (exit-код дочірнього процесу пробрасується), у non-TTY/CI лише текстова підказка - exit 0. `confirm()` живе тут і імпортується у fix-configs
- `fix-configs.mjs` імпортує логіку з check-images.mjs, показує план і чекає підтвердження (`--yes`/`-y` пропускає; не-TTY без `--yes` нічого не змінює). Застосовує лише безпечні правки (insert/move, по одній з повторним аналізом), exit 1 при збої запису. Артисти вставляються в кінець групи свого першого релізу (`// дата slug`); якщо групи нема - лише рекомендація. Записи без файла та дублікати НЕ видаляє - лише рекомендує. Коментар-дата releases регенерується (`UNRELEASED` за coming_soon), інлайн-коментарі artists зберігаються. Похідна мапа `releaseDates` у тому ж файлі теж звіряється й виправляється (вставка/оновлення; очікувана дата - з каталогу, не з коментаря масиву, щоб два застарілі місця не суперечили одне одному); зайвий ключ без запису в масиві - лише рекомендація
- Дані релізів: `../sentimony-nuxt/server/data/sentimony-db.yml` (джерело істини; парситься devDep `yaml` через динамічний import) -> fallback `https://sentimony.com/api/releases` (для CI/без сусіднього чекауту; тож worktree створюй поруч із клоном) -> без даних пропускає хронологію. Порядок саме такий: API віддає **задеплоєний** каталог і відстає від незасинхронізованих правок yml - з API-first правка дати в yml не помічалась. Поле `releases[].artists` (рядок зі slug через кому) дає першу появу артиста без парсингу HTML

## create-th / create-og (scripts/, macOS)
- `sh scripts/create-th.sh <a_xl.jpg> [more…] [-q 69] [-f]` - `_th.jpg` поруч, довша сторона 240px, пропорції зберігаються (`sips -Z`). `sips`-only, без залежностей
- `sh scripts/create-og.sh <a_xl.jpg> [more…] [-c|-t|-b [±N]] [-q 69] [-f]` - 1200×630 `_og.jpg` (cover+crop через ImageMagick, `brew install imagemagick`). Кроп `-c` center (деф) / `-t` top / `-b` bottom + опційний офсет % (`-N` вниз, `+N` вгору); resize→crop у два кроки через temp `.miff`, тож результат завжди рівно 1200×630
- Обидва: приймають кілька джерел (не-`_xl.jpg` з glob тихо пропускаються), `-q` якість (деф 69), `-f` перезапис; наприкінці `open -a ImageOptim` на всі результати (async, застосунок закрити вручну). Ці скрипти навмисно НЕ в `package.json` - прапорці конфліктують з парсером npm

## Tech Stack
Vue 3 (`<script setup>` + TypeScript) · Vite · vue-router 5 · Tailwind CSS v4 · lucide-vue-next · @unhead/vue · v-wave. No UI component library (shadcn-vue/Reka UI removed) - `ui/`-style components are hand-rolled.

## Architecture
- SPA, **not Nuxt**. Entry: `app/main.ts` -> `app/app.vue` -> `<RouterView>`.
- **Manual routing** in `app/router.ts` (one explicit route per page, no file-based routing). New page = create `app/pages/X.vue`, register it in the router, add a menu item in `app/components/AppHeader.vue`.
- `~/` and `@/` both alias `app/` (vite.config). **No component auto-import** - import every component explicitly.
- Code style: 2-space indent, single quotes, no semicolons; components PascalCase, composables `useXxx`, data/utility modules kebab-case.
- `app/components/ui/` holds hand-rolled presentational primitives (no UI library): `Description.vue` (glass panel wrapping the page description slot, used by `ImagePageLayout` and `index.vue`). `ImageLightbox` is hand-rolled (`Teleport` + `Transition`, dark overlay + glass surface), no Dialog/UI dependency. Gotcha: його keydown-слухач (Esc/стрілки) і завантаження розміру живуть у `watch(open, …, { immediate: true })` - `immediate` обов'язковий, бо з deep-link `?img=` лайтбокс монтується вже відкритим.
- Image grids: item components (`Item`, `SvgItem`, `SvgImageItem`) call `preventDefault()` on plain left-click and emit `@select` - a page rendering them **must** listen to `@select` and render `<ImageLightbox>`, else the click is dead. All image pages (releases, artists, svg-icons, svg-images, backgrounds, events, playlists, videos) wire this up. Cmd/Ctrl+click still opens the original in a new tab.
- Titles: `app.vue` sets `titleTemplate: '%s · Digital Keeper'`; each page passes only its bare name (e.g. `'Releases'`); `NotFound.vue` overrides the template.
- Image pages share `ImagePageLayout.vue` (wrapper + h1/icon + slots: description/sort/default grid/lightbox) і generic `SortSelect` (`generic="T extends string"`); lightbox src/title через `useLightboxImage` (useImageNavigation.ts).
- `ImagePageLayout` grid: `grid-cols-2 sm:grid-cols-3 lg:grid-cols-6` (рівно 6 карток у рядку на desktop), sort-select по правому краю контейнера (`max-w-7xl`). Gotcha: item-компоненти (`Item`/`SvgItem`/`SvgImageItem`) рендерять лейбл розміру завжди-присутнім span із `min-h-4` (не `v-if`) - резервує висоту, щоб async-HEAD не давав layout-shift; той самий патерн у ImageLightbox. Не міняй на `v-if`.
- Lightbox URL: `?img=` містить **bare slug** без розширення і без `_th`/`_xl`-суфікса (`stripKey` в useImageNavigation зрізає обидва); `activeKey` шукає повний файл у списку сторінки, старі лінки з `.jpg`/`.svg`/`_th` теж резолвляться.
- Розміри файлів: jpg - `formatFileSize` (KB/MB), svg - `formatSvgFileSize` (`6477 B` / `58943 B (58 KB)` від 10 KB).
- Composables: `useImageSort` (`sortImages()` + size map, releases/artists), `useListSort`/`useImageSizes`, `useImageNavigation`, `useFileSize`. Усі 8 image-сторінок мають сортування за розміром (HEAD content-length); у router.ts 9 роутів (index + 8 image-сторінок) плюс catch-all NotFound.
- Images: `public/assets/img/<folder>/`, thumbs `_th.jpg`, full-size `_xl.jpg`. Gotcha: grid item-компоненти (`Item`/`SvgItem`/`SvgImageItem`) навмисно вантажать `_xl` у сітці (`Item.vue`: `image.replace('_th.jpg','_xl.jpg')`) - не "виправляти" назад на `_th`. Конфіги в `app/data/*.ts` тримають `_th`-імена; `_xl` виводиться на льоту.
- Image config arrays live in `app/data/*.ts`, not in pages - new page with images = data file in `app/data/` + entry in `PAGES` of `scripts/check-images.mjs`.
- `checkImages` у vite.config.ts обгортає `printUrls` (звіт після банера, з `--no-prompt`) і `bindCLIShortcuts` (додає хоткей `f` → `fix-configs.mjs --yes`). Prompt під dev навмисно НЕ робимо: vite тримає власний readline на stdin для `r/u/q`, другий readline конфліктує з ним і ламає raw-mode
- SPA fallback: `/* /.netlify/functions/server 200` в `public/_redirects` → `netlify/functions/server.mts`: логує промахи `[404] [BOT|USER] ip => path` (Netlify → Logs → Functions, 24h), віддає shell - 200 для відомих маршрутів, справжній 404 інакше. Нова сторінка = додати шлях у `SPA_ROUTES` функції (sync із `app/router.ts`). Реальні файли йдуть з CDN, функцію не чіпають.
- `netlify/edge-functions/`: `blocking.ts`, `gone.ts`, `redirects.ts`, `remove-trailing-slash.ts` - спрацьовують до `_redirects`/fallback-функції.
- Легасі-301 в `_redirects` мають пріоритет над fallback (first match) - **на проді**. Локально `netlify serve` бреше (301 провалюються у функцію), а `netlify dev` не пускає промахи до функції (Vite сам віддає shell) - перевіряти роутинг лише на stage-деплої.
- PWA (content.sentimony.com, same-origin, без редиректів на sentimony.com - cross-origin `start_url` заборонений браузерами): `public/manifest.webmanifest` (theme `#052e16`, `categories`, **без `orientation`**), `public/sw.js` (навмисно network-first **без кешу** - існує лише щоб зробити застосунок installable), реєстрація SW у кінці `app/main.ts`, meta/link у `index.html`. Іконки `public/assets/img/pwa/` - `icon-{192,512}.png` (`purpose:any`) + окремі `icon-{192,512}-maskable.png` (~52% safe-zone, не переюзати `any`-іконку як maskable). Gotcha: `<meta name="mobile-web-app-capable">` (стандартний) + `apple-mobile-web-app-capable` для старих iOS - apple-only варіант deprecated, потрібні обидва.

## Data Structure
### Key Fields in Database (`sentimony-nuxt/server/data/sentimony-db.yml`)
- `releases[].slug` - release identifier (e.g., "va-fantazma")
- `releases[].date` - release date in ISO format (e.g., "2007-02-09T12:00:00.000Z")
- `releases[].tracklistCompact` - tracklist with artists in `<b>Artist Name</b>` tags
- `releases[].creditsCompact` - credits with artists in `<a href='/artist/slug'>Artist Name</a>` tags

### File Naming Conventions
- **Releases**: `{slug}_th.jpg` (e.g., `va-fantazma_th.jpg`)
- **Artists**: `{slug}-{number}_th.jpg` (e.g., `harax-01_th.jpg`, `irukanji-02_th.jpg`)

## Sorting Logic
Both `releaseImages` and `artistImages` are sorted by **release date (oldest first)**, starting from va-fantazma (2007-02-09); artists appear in order of their first release appearance.

## Artist Numbering (category_id)
Inline `// NNN slug (role)` comments in `artist-images.ts` mirror sentimony-nuxt's `artists[].category_id` (3-digit badge on the site). Algorithm: `irukanji` forced `001` (label founder, pinned in a `// founder` block at the top, out of chronological order); everyone else numbered by first appearance walking `sentimony-nuxt` releases (date order, `releases[].artists` order) interleaved with events (`db.events`, by date); artists never appearing get the tail, alphabetical by slug. `// not in artist db` marks names with no artist record (feat. collaborators, or curator-added credits like artwork-only contributors) - never numbered.
- `check-images.mjs` has `CHRONOLOGY_EXEMPT` (currently `['irukanji']`) so the founder override doesn't trip the artist-chronology check.
- Gotcha: `releases[].artists` sometimes uses a different slug than the artist's real `artists[].slug` (dashes dropped, alias name) - e.g. `ers`→`e-r-s`, `alientime`→`alien-time`, `ka`→`ka-art`. Such artists silently fall to the alphabetical tail unless aliased by hand when recomputing.
- Manual overrides feed the recompute: `releases[].artists`/`db.events` lineups sometimes miss real credits (compiler DJs, co-organizers) the curator knows about but that never made it into sentimony-nuxt's data. These are injected as extra slugs on a specific release/event date before numbering runs (e.g. `va-true-story` compiled-by `iorlovskyi`+`zea`; `shift-space` co-organizer `hagen`), so the artist's number reflects their true first-appearance date, not a later DB-visible one.
- No script commits this numbering to the repo yet - it was computed by hand once (session-local scripts, not checked in). Recompute from `sentimony-nuxt/server/data/sentimony-db.yml` (`releases` + `events` + `artists`) plus the manual-override list above if the catalog changes.
- `artist-images.ts` also exports three derived maps used by the Artists page, all regenerated from the file's own comments / the catalog YAML - keep in sync when the catalog changes: `artistsWithoutImages` (slugs of `// 'slug'` commented artists with no portrait, shown as placeholder cards under the "All" toggle), `artistDates` (slug→first-appearance date, covers both portrait and placeholder artists; drives the Date Joined sort), and `artistIds` (slug→`category_id` from `db.artists[slug]`, shown as "Artist ID" in the lightbox; `ka`→`ka-art` aliased, `not in artist db` artists omitted). The Artists page weaves portrait + placeholder artists into one sorted list; the lightbox navigates portrait artists only.

## Key Files
- `app/data/release-images.ts` - Release images sorted by date (~101 releases: 2007-2026); also exports `releaseDates` (slug→date) for the lightbox Release Date line - похідні дані, їх підтримує `fix:configs`
- `app/data/artist-images.ts` - Artist images sorted by first appearance (~102 with portraits); also exports `artistsWithoutImages`, `artistDates`, `artistIds` (see Artist Numbering)

## Future Tasks
- [ ] Add images for the ~124 artists that appear in releases but lack images: they are kept as `// 'artist-slug' (date release-slug)` comments in `artist-images.ts`
- [ ] Verify the origin of `astrocat`, `gribessa`, `tairam` (not found in tracklistCompact/creditsCompact)
- [ ] Consider separate arrays for artwork/mastering roles (`makus` is a mastering engineer, credited in a service role)
- [ ] check-images: кешувати відповідь API у `.cache/` (gitignored) як офлайн-fallback замість читання export із сусіднього репо

## CI
`.github/workflows/ci.yml` (push у будь-яку гілку + PR; push потрібен Auto Reviewer, бо gate приймає CI лише з `push`/`workflow_dispatch`): `sh scripts/skills.sh` → `scripts/check-skills.sh` (у `.claude/skills` і `.agents/skills` рівно скіли, які вмикає `skills.sh`) → один `skl-x rm` → `check-skills.sh --removed` (нічого не лишилось, висячі симлінки теж) → `npm ci` → typecheck → build → install chromium → `test:pages`. `timeout-minutes: 10`, concurrency скасовує застарілі рани.
- `.github/workflows/auto-reviewer.yaml` (`Auto Reviewer`): викликає `sentimony/github-workflows/.github/workflows/shared-auto-reviewer.yaml`, закріплений повним SHA коміту з `main` того репо з версією в коментарі (`@<sha> # vX.Y.Z`; закріплення лише в рядку `uses:` caller-а); після `CI` чекає job `smoke`. Секрети `AUTO_REVIEWER_YNGWALD`, `CLAUDE_CODE_OAUTH_TOKEN`. Робоча тека `.auto-reviewer/` gitignored. `workflow_run` бере caller з default-гілки, тож до мержу PR-копію запускає лише `pull_request`.
- `scripts/smoke-pages.mjs`: `ROUTES` - **третє** місце синку роутів (з `app/router.ts` + `SPA_ROUTES` у server.mts). Нова сторінка = додати шлях у всі три. Запускає vite напряму (не через npx), щоб kill не лишав zombie на порту.

## ADR

1. Перед архітектурною зміною прочитай релевантні чинні рішення (`docs/adr`), [політику ADR](docs/adr-adoption/policy.md) і [шаблон](docs/adr-adoption/templates/adr.md); за суперечності покажи її власнику, а важливі погоджені рішення записуй за політикою.
