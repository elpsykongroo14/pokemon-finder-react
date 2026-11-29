08-07-26 porting non-DOM tests to the React project

first tests to land in pokemon-finder-react: sanitize.test.ts, sprites.test.ts, api.test.ts. logic in all three unchanged from the vanilla/TS versions none of them render anything or touch the DOM the way React Testing Library assertions would, so this migration didn't need RTL at all. worth noting explicitly: not every test in a framework migration has to change, only the ones coupled to the old rendering mechanism.

had to actually build the test runner first though, nothing was wired up yet. added vitest.config.ts (environment: jsdom, globals: false same reasoning as the main repo, ported unchanged) and jsdom as a devDependency. jsdom is needed even for sanitize.test.ts, which never renders anything itself escapeHTML's implementation calls document.createElement internally, so the test needs a fake document to exist even though the test code never queries one.

copied .env.test over unchanged (VITE_TCG_PROXY=https://fake-proxy.test) without it, fetchTCGCards's on api.test.ts fail loud guard fires during every test run since there's no real .env in a fresh checkout.

two real decisions, not just copy paste: wrote the tests as .test.ts instead of .test.js, since this project has no allowJs/checkJs history to be incremental about the way the vanilla repo did meaning these test files are now actually type checked, unlike their .js ancestors. and updated the vi.resetModules() + dynamic import trick in api.test.ts from ./api.js to ./api.ts, matching the explicit extension import convention the vite react-ts template already uses (main.tsx imports './App.tsx' the same way).

08-11-26 decomposing the display: components instead of render.ts functions

built the five components that replace what render.ts used to do imperatively. TypeBadge/TypeBadgeList, StatBar/StatBarChart, SpriteDisplay, MetaInfo, composed under a PokemonCard container. typeColors and the mainStats/MAX_STAT ordering moved from render.ts's shared scope into the one component that actually uses each (TypeBadge, StatBarChart) instead of a shared module colocation over premature sharing, promote to lib/ only when a second consumer shows up. SpriteDisplay imports getSpriteUrl from lib/sprites.ts unchanged.

StatBarChart computes highestValue with Math.max() directly in the render body instead of storing it in useState derived, not stored, recalculated fresh every render off of stats, no effect needed to keep it in sync. named this explicitly as the trap to avoid going forward: if a value can be computed from props/state you already have, don't give it its own useState.

MetaInfo intentionally drops flavor text for now that lives on the /pokemon-species endpoint, which usePokemon doesn't fetch (only /pokemon). left a TODO rather than silently faking it or expanding the hook's scope mid component build.

PokemonCard owns shiny toggle state via useState and drills it one level into SpriteDisplay. PokemonCard itself never reads shiny, purely a pass through first real feel of prop drilling. deliberately not reaching for Context yet even though the future phase's pain (favorites/team needing the same shiny state from a sibling branch) is visible from here; i will be letting the friction be felt before naming the fix.

08-13-6 favorites via context + useReducer

built the "wrong" version first on purpose: lifted favorites into App with useState, threaded isFavorite/onToggleFavorite through PokemonCard into a new FavoriteButton purely as pass-through props. PokemonCard never read either value itself, just forwarded them, one hop was enough to feel the actual cost: a component's signature polluted by a concern it doesn't own, and any future nesting multiplies it. that's the argument for Context, not a "React best practices say so" default.

refactored into src/context/FavoritesContext.tsx: createContext + useReducer + a useFavorites() hook that throws if called outside the provider instead of silently returning null. reducer (ADD/REMOVE) stays pure, no localStorage inside it. persistence moved to a useEffect keyed on the favorites array, since writing to storage is a side effect of state changing, not part of the state transition itself. lib/favorites.ts slimmed down to loadFavorites/saveFavorites, pure I/O only, wrapped the JSON.parse in try/catch since corrupted localStorage shouldn't crash the app on mount.

useReducer(reducer, undefined, loadFavorites) uses the lazy initializer form, same reasoning as usePokemon's AbortController pattern: only pay the read cost once, on mount, not every render.

context exposes named functions (toggleFavorite, removeFavorite) instead of raw dispatch, keeps the action shape as an internal detail of the provider. FavoriteButton stays a plain prop driven component, doesn't call useContext itself, only PokemonCard does since it's the one that owns the concern deliberately not sprinkling useContext into every component that touches favorites adjacent UI.

decided against moving shiny into Context: single component concern, nothing else reads it yet, no felt friction to justify it. decided against Redux/Zustand for the same reasoning in reverse one shared slice, two consumers, changes only on click, Context+useReducer is correctly sized. no state library earns its cost here.

08-15-26 evolution chains and type effectiveness

ported TYPE_CHART + computeDefensiveChart into lib/typeEffectiveness.ts, unchanged from render.ts, static game data, no API round trip needed, same reasoning as typeColors. buildEvolutionTree moved into lib/evolution.ts, pure ChainLink→EvolutionNode reshape, framework agnostic. added collectEvolutionNames alongside it, same recursive skeleton as buildEvolutionTree but flattening instead of nesting (flatMap vs map).

EvolutionNode.tsx is the first recursive component in the project renders itself per child for branching chains (Eevee's 8). learned that a type and a value can share a name in the same file (interface EvolutionNode + function EvolutionNode coexist, separate TS namespaces) but aliased the import anyway for readability. base case (no children) and recursive case share one `stage` JSX block to avoid duplicating markup.

wiring: added optional `{ signal }` to fetchSpecies/fetchEvolutionChain in api.ts, matching fetchPokemon's cancellation support needed once useEvolutionChain could fire a stale request race. useEvolutionChain does the two-step sequential fetch (species → chain, since the chain's URL only exists after species resolves), builds the tree, then batch-fetches every stage's sprite in parallel via Promise.all, and necessary since components can't await mid ender the way the old async renderEvolutionNode could. per stage sprite failures are swallowed individually so one broken stage doesn't kill the section.

EvolutionSection owns the loading/error/no evolution/success branching and mounts into PokemonCard as one more pass through prop, same pattern as every other card section. three separate commits: pure logic, wiring, sprites kept intentionally split since only the last two touch anything network facing.

08-18-26, team builder: reducer level invariants

built the team roster as useReducer, not another useLocalStorage backed dispatch like favorites state here is { members, error }, and error is transient UI state that has no business being written to disk on every toast, so persistence stays a useEffect keyed on state.members only, never the whole state object.

max 6 and duplicate checks live in teamReducer itself, not the click handler a rejected ADD returns members untouched with error set, so "team full" is a state the reducer structurally refuses to produce rather than a fact every future call site has to remember to check.

kept the auto-dismiss timer out of the reducer on purpose reducers stay pure, so the setTimeout(clearError, 3000) lives in TeamButton's useEffect instead, cleaned up on every re fire so a second rejection can't have its timer clear a newer error message.

TeamSlots always renders exactly 6 <li>s (filled or empty) instead of team.map(), direct port of renderTeam()'s fixed slot layout from the vanilla version a roster with capacity reads differently than an unbounded list, same data shape as favorites but a different UI metaphor on purpose.

08-18-26 compare mode: derived state closes the p1Bar/p2Bar bug for good

the bug in the vanilla project never really "forgot a null check" it was that highlightStats() stored highlight state in DOM classNames that had to be kept in sync by hand, across two separate querySelectorAll index lookups, and one branch got the sync right while the other didn't.

so nothing about "which stat wins" gets a useState anywhere. compareStat(left, right) is a pure function in lib/, called directly inside CompareStatRow's render body recomputed from the two props it's given, every render, with nowhere for it to disagree with the values it's rendering next to. no useEffect syncing a winner flag after the fact, which is exactly the pattern that would've reintroduced the same bug shape with hooks instead of DOM classes.

matching is by stat name (stats.find(s => s.stat.name === statName)) in both CompareStatsChart branches, not by array index, the actual mechanism behind the original bug (bars assumed to line up positionally between two separate DOM queries) isn't fixed here so much as it's not expressible in this code at all.

promoted STAT_ORDER/STAT_LABELS out of StatBarChart into lib/stats.ts once CompareStatsChart needed the same constants, getOrderedStats stayed behind in lib/stats.ts but isn't used by compare mode, since CompareStatsChart works off raw find() by name instead not everything tied to a promoted constant has to move with it.

self compare guard (isSelfCompare) is a boolean computed from data/compareData at render, not a shared error div getting hidden/unhidden defensively like vanilla's errorDiv

08-23-2026 Routing and Shareable URLs: goal is to replace manual popstate history hacking with React Router, make every view deep linkable

ended up installing react-router-dom (v7 declarative mode),

shipped:

a route table:/, /pokemon/:name, /compare, /team, \* (404 page).

A Layout component (title, nav, global, favorites) wraps all routes via a pathless layout route + <Outlet />.

a PokemonPage that reads the selected Pokemon from useParams instead of local state.

a comparePage that reads both compare slots from useSearchParams (?a=&b=) instead of a compareMode boolean + string state.

FavoritesList/TeamSlots dropped their onSelect prop, naviguate via <Link> directly instead of a callback threaded down from App.

Retired CompareButton's toggle API and replaced with a plain nav button (compare is now one way navigation not a toggle)

key decisions: pokemon name is a path param (single required resource) compare targets are query params (optional, two independent slots). Declarative router mode kept, not framework/data mode, no reason to replace the existing usePokemon fetch hook pattern

08-24-2026 TCG library: reducer + portal, and the view toggle finally dies

library became real routes instead of a hidden view: /library (featured, shuffled) and /library/:name (search). replaces showLibrary/hideLibrary/restoreLibraryState entirely, router already does what that pushState hand rolling was doing.

useTCGLibrary hook: useReducer owns {cards, status, error} since a fetch resolves all three atomically, sortMode stays a separate useState next to it since it changes independently of any fetch. sorted cards are useMemo'd off cards+sortMode, never stored derived state killed the p1Bar/p2Bar bug back in compare mode, same rule applies here.

hit a real bug before writing the effect: fetchTCGCardsBatch swallows every per card error into [], so checking err instanceof AbortError in the catch block would never fire on a cancelled featured cards batch. switched to checking controller.signal.aborted right after each await instead of trusting the error type, more robust in general, not just a workaround for this one function.

added {signal} to fetchTCGCards/fetchTCGCardsBatch in api.ts, matching fetchPokemon/fetchSpecies, wasn't needed in vanilla since nothing there could unmount mid fetch.

modal is Modal.tsx (generic, createPortal into document.body) wrapping TCGCardModal (the pokemon specific content). escape key + body scroll lock are both useEffect cleanup functions now instead of manual .hidden toggling, closing the modal = unmounting = cleanup runs itself. getCardMetaRows moved to lib/tcg.ts as a pure function returning data instead of building an innerHTML string, means escapeHTML's job disappears entirely, JSX escapes {value} by default.

deliberately dropped the IntersectionObserver batching from renderCardGrid. that existed to stop 250 sequential appendChild calls from janking the thread, react's reconciler doesn't have that cost profile, loading="lazy" on the imgs is doing the actual heavy lifting either way. noted as a tradeoff to revisit with virtualization if card counts ever grow past a few hundred, not assumed away.

SearchBar got a placeholder prop instead of a new search component, first real payoff of building it generic back then.

08-26-2026 debounce live search and autocomplete

shipped live autocomplete on the search bar, typing filters against the cached pokemon name list, shows up to 8 ranked matches (prefix matches before substring matches) and previews the currently highlighted match (sprite, name, dex number) before commiting to a search, full keyboard support and mouse support, both wired to trigger the actual search immediately.

this was the last vanilla js feature left to port and it was the hardest one, the original implementation depended on a module level AbortController variable that had to be manually reassigned on every keystroke to keep cancellation working. That pattern has no equivalent in a function component (there's no persistent module state to hang a mutable controller off). Porting it honestly, instead of papering over the gap, forced a real answer to "how does React want you to cancel stale async work?"

the build:

lib/autocomplete.ts: pure filterNames(), ported and unit testable in isolation, same pattern as sprites.ts/sanitize.ts.

hooks/useDebounce.ts: a generic hook that debounces a value, not a callback. Chose this over a hook wrapping the vanilla debounce<Args> callback pattern specifically to avoid stale-closure bugs that come from re created callbacks on every render; a debounced value plugs cleanly into useEffect dependency arrays instead.

hooks/useAutocomplete.ts: owns all six pieces of interaction state (query debounce, matches, highlight index, preview, open/dismissed) and both useEffects one resetting the highlight when matches change, one fetching the preview for the highlighted name (not the raw query those diverge during keyboard nav) with AbortController cleanup.

components/SearchBar.tsx: first real use of useRef for imperative DOM access (refocusing the input after a mouse-click selection), plus a fix for a classic autocomplete bug: onMouseDown={e => e.preventDefault()} on each option, to stop the browser from blurring the input (and closing the dropdown) before the click handler fires.

08-29-2026 infra + first three components:

added @testing-library/react (jest-dom and user-event were already devDependencies but the render()/screen half of the stack was missing). new src/test-setup.ts registers jest-dom's matchers via the /vitest entrypoint and calls cleanup() in an afterEach necessary by hand since vitest.config.ts runs with globals: false, so RTL's own auto cleanup hook never fires. wired into vitest.config.ts via setupFiles.

FavoriteButton.test.tsx: first RTL test in the project. getByRole over className/test-id on purpose aria-pressed was already correct on the button, so no accessibility gap to work around. three cases: unfavorited render, favorited render, onToggle fires on click via user-event.

PokemonCard.test.tsx: first use of vi.mock, and the harder case the
component composes six children plus useFavorites, and EvolutionSection fetches for real on mount. mocked useFavorites and every child not under test (TypeBadgeList, StatBarChart, MetaInfo, evolutionSection, TeamButton) so the test only proves PokemonCard's own two jobs: shiny toggle state and favorite button wiring, not re-proving what each child already gets tested for on its own. hit the vi.mock hoisting gotcha here vi.mock calls get hoisted above regular imports, so a plain `const toggleFavorite = vi.fn()` referenced inside the factory throws a TDZ error; fixed with vi.hoisted()

FavoritesList.test.tsx: opposite call from PokemonCard this component's whole job is rendering real favorites state, so mocking useFavorites would test nothing real. wrapped render() in the real FavoritesProvider + MemoryRouter instead (Link needs a router in the tree; MemoryRouter over BrowserRouter since it doesn't touch the real URL bar). seeded state by writing straight to localStorage before render, same mechanism useLocalStorage's lazy initializer already reads from, no backdoor needed. jsdom's localStorage is a real singleton shared across tests in a file though, so added beforeEach(() => localStorage.clear()) to stop state leaking test to test. also first use of queryByRole (returns null instead of throwing) to assert a favorite is gone after removal, versus getByRole for asserting something exists.

09-02-26: testing pass: reducers + pure lib layer:

Landed on splitting the work bottom-up pure functions and reducers first, since they need nothing but Vitest, no DOM, no mocking gymnastics before touching anything that needs React Testing Library. Figured getting the AAA pattern and "test behavior not implementation" solid on boring, deterministic functions first would make the RTL stuff land better later, rather than learning both at once.

Wrote full coverage for both reducers first teamReducer and tcgLibraryReducer. The one that actually taught me something: tcgLibraryReducer's FETCH_START case deliberately throws away the previous search's cards instead of spreading ...state, specifically so a stale results grid doesn't sit behind the loading spinner looking like it belongs to the new search. Wrote a test that arranges a state with stale cards already in it before dispatching FETCH_START, so the test can actually catch someone "cleaning up" that line back to the more obvious-looking spread later.

Then knocked out the rest of the pure lib/ layer: statComparison, stats, evolution, autocomplete, typeEffectiveness, tcg. A few things worth remembering from this batch:

evolution.ts was my first recursive function to test had to actually think about base case vs. recursive case as distinct things to prove, not just "call it once and check the output."

typeEffectiveness.ts has a full 18×18 type chart realized fast that hand-testing every matchup is a waste of time, and the better move for a big static data table is a couple of targeted behavior checks (a plain weakness, a plain resistance, an immunity, and the 4x dual-type compounding case) plus a separate "data integrity" test that walks the whole table checking every referenced type name is real, which is the actual bug this kind of file is prone to: typos, not logic errors.

09-04-2026: testing pass: hooks (useDebounce, useLocalStorage, usePokemon, useAutocomplete)

First real hook testing session. Had to settle the actual mechanics before writing anything: useState/useEffect need a fiber to hang state off of, so a hook can't be called from a plain test function the way a pure function can needs either a real consuming component rendering it, or renderHook standing in as a throwaway host. Went with renderHook for everything this session since none of these six hooks are meaningfully owned by one component; noted useFavorites/useTeam are the opposite case (already covered indirectly through the components that use them) and will only need renderHook for their outside-provider throw guard, not the whole hook.

useDebounce first, since it's dependency free and it's the one every other async hook in this session builds on. Used vi.useFakeTimers() + vi.advanceTimersByTime() instead of real waits a debounce test suite that actually sleeps 300ms per assertion doesn't scale and gets flaky under load.

useLocalStorage next, mostly to establish that jsdom's localStorage is real, not something to mock same reasoning FavoritesList.test.tsx already leaned on, just applied one layer down.

usePokemon is where the real complexity started. Mocked lib/api.ts at the module boundary with vi.mock + vi.hoisted (same TDZ gotcha as PokemonCard.test.tsx, vi.mock factories get hoisted above the import that would otherwise define the mock fn) instead of mocking fetch directly, so the test only proves "does this hook manage loading/data/error given what fetchPokemon returns," not the network layer that api.test.ts already owns. New tool: waitFor, needed because promise resolution lands a tick after the synchronous loading = true, asserting on data immediately instead of waiting for it would've been flaky by construction, not just occasionally.

useAutocomplete composed everything above. Explicitly did not re-test debounce timing here it already has its own file, so useAutocomplete's tests get to trust it as a building block instead of re-litigating 250ms delays. That decision also killed fake timers for this file: mixing vi.useFakeTimers with waitFor's own internal polling is a known way to hang a test, so went with real elapsed time instead, since the delay's short and the isolation already exists elsewhere. Slower test file, on purpose.

09-06-2026: testing pass: hooks, part 2 (useEvolutionChain, useTCGLibrary, useFavorites, useTeam) hook coverage complete

Closed out the fetch driven family. useEvolutionChain is a genuinely different shape from the last three: two sequential mocked calls (fetchSpecies → fetchEvolutionChain, the second can't even start until the first resolves since the evolution chain URL only exists inside the species response) followed by a parallel fan out (Promise.all over every stage's sprite). Deliberately didn't re-test buildEvolutionTree/collectEvolutionNames here those already have their own pure unit tests, same "trust the tested building block" rule as useAutocomplete not re testing debounce timing.

Two tests worth remembering the reasoning behind. First: proving the sprite fan out is actually parallel, not an accidentally sequential await in a loop that happens to produce the same final output. Couldn't assert on timing directly, so tracked an inFlight counter that increments on call and decrements on resolve a sequential version could never push that above 1, Promise.all should. Second: one stage's sprite fetch failing shouldn't take down the whole tree, just that one sprite (.catch(() => null) per-name, not wrapped around the whole Promise.all) tested by rejecting only the charmeleon fetch and asserting the tree structure is untouched while just that one sprite comes back null. That distinction — "one image missing" vs "whole feature broken" is exactly what'd get silently inverted if someone moved the .catch to the wrong scope during a refactor.

useTCGLibrary was the most structurally different: state lives in a useReducer (tcgLibraryReducer, already unit-tested in isolation) instead of scattered useStates, so the hook level tests only needed to prove the wiring, does the async side dispatch the right actions at the right moments. not re-litigate transition logic the reducer's own tests already cover. Two data sources funnel into that one reducer (named search vs. featured/shuffled), which meant mocking three API functions instead of one and deliberately leaving shuffleArray/sortTCGCards unmocked, since both already have their own pure-logic tests. Featured-view test checks the shape of the request (25 names, all drawn from the mocked full list) instead of the exact picks, so the test doesn't become secretly dependent on Math.random().

useFavorites/useTeam closed the hook list out, and correctly ended up tiny one test each. Both hooks are just a useContext read plus a guard clause; everything else they touch (add/remove, persistence, team capacity rules) already gets exercised through the components that actually consume them, so testing it a second time here via renderHook would've been duplicate coverage dressed up as new tests. The only genuinely untested line in either hook was the throw itself "fail loud with a clear message" instead of a null-pointer crash three calls later so that's the one thing each file checks, matching the exact error string. Also had to learn the vi.spyOn(console, "error").mockImplementation(() => {}) pattern here for the first time React logs to the console any time a component throws during render regardless of whether something catches it, so without suppressing it, a correctly passing test still prints scary looking noise into the test run.

09-07/11-2026 Component test coverage:

Component test files completed this session (all colocated under src/components/, RTL + Vitest, no snapshot tests):

Concepts covered this session: query priority hierarchy and why it enforces "behavior not implementation"; get/query/find semantics; user event vs fireEvent; the mock hook vs real provider decision framework (and its inverse: composing real children once they're independently trusted); portals and why screen (not container) is required; regression tests as encoded bug memory; test input selection that specifically distinguishes correct logic from a coincidentally passing wrong version; ARIA live regions (role="status"/role="alert"); ARIA table roles; ESLint's exhaustive deps blind spot around missing cleanup functions; ARIA region role via aria label.

09-12/14-2026 Context layer tests finished, pages tests started"

close off the Context test files by finishing the remaining files, FavoritesContext.test.tsx, TeamContext.test.tsx, TeamButton.test.tsx and TeamSlots.test.tsx.

then proceeded to get started on the pages folder, kicking things off by working on NotFoundPage.test.tsx, atrivial component, tested anyway since it's the router's only fallback and nothing else exercises it.
then Layout.test.tsx the SearchBar is trusted but not cheap (real fetch via useAutocomplete), so mocked the whole component (new technique) instead of a hook. Used real nested routes instead of mocking useNavigate, to assert on actual URL-driven content changes rather than call arguments. Includes a test proving the NavLink's end prop comment's claim (Home doesn't false positive as active on nested routes).

09-17-2026: follow up reminder

after finishing the testing pass and moving onto builiding the CI/CD parity for the react app discovered tcg-proxy (the live Worker) is missing the TCG_CACHE/TCG_RATE_LIMITER bindings that exist on the orphaned pokemon-finder Worker instead — wrangler.jsonc deploys apparently targeted the wrong Worker name at some point. Needs a follow-up: fix tcg-proxy/'s config so one file, one name, and redeploy with bindings attached to the right Worker

09-21-2026: UI rehaul, R0 baseline & ground rules

Hygiene fixes shipped to main: TypeBadge fallback typo, /Library → /library
(with its test), stray <Route />, MAX_STAT 225 → 255.

CI now runs on ui/rehaul, includes a build step, and deploys a preview.
Audited which tests depend on class names (the "class contract", see roadmap 8.3).

10-09-2026: UI rehaul, app shell, navigation & theme engine

Token cutover finished: colors, shadows, durations and fonts moved to the new system; tokens.css retired; aliases remain until R5-R8. Decisions: border-default points at border-hairline for legacy components; sunken uses a new surface-well role; font-mono split into display and body.
Added the type-reactive Backdrop (diagonal for dual types, tint capped at 22% so text stays above 4.5:1), secondary theme variables, and @property-based fades.
Route transitions: React Router’s viewTransition option does nothing under BrowserRouter, so navigation goes through useViewTransitionNavigate (main nav and search only).
Fixed: a new visitor’s animation default now follows the OS reduced-motion setting.
Known, owned by R5: stat bars not visible, unstyled Compare button and View Cards link, danger red at 4.19:1 on cards.

10-14-2026: UI rehaul Pokemon page

Built the sprite pipeline: resolveSprite returns { url, kind } through a mode-aware fallback chain (animated Gen V → static pixel → artwork), with an animate switch that swaps GIFs for stills when animations are off, and integerScale for crisp pixel art. Spike result: animated sprites present for every Pokémon tested except #650 (the chain, not an ID range, handles the gaps).
Stage + Console layout with Info/Stats/Evolution tabs; TabPanel keepMounted lets Stats replay its staggered fill each time it opens. StatBarChart now uses StatMeter; dead StatBar needs to be removed. MetaInfo labels are real row headers.
Compare and View Cards are now real links via TransitionLink, built on the Part 8 view-transition hook; Back/Forward stays instant.
Page logic is one discriminated union (getPokemonPageState); loading is a skeleton built from the real layout; error and not-found use MessageBox.
Deferred: shiny sparkle and button response animations; remaining getSpriteUrl callers (SearchBar, team, favorites) because they persist URL.

10-20-2026: UI rehaul, R6 Home, search, favorites & states

Errors became data: getJSON throws a typed HttpError (in its own file, so tests that mock api.ts can't swallow it) and classifyFetchError maps anything thrown to "not-found" or "unreachable". usePokemon now returns that kind, derives loading instead of storing it (fixed a one frame "not found" flash, and a stale finally that switched loading off after an abort), and exposes retry(). Every failure sentence lives in lib/copy.ts; FailureMessage decides alert vs status and whether Retry shows; focus moves to a stable wrapper before Retry removes itself.
Home: pickEncounterId(random) is pure (the dice are injected). getSessionEncounterId reads before it writes, so StrictMode's double call is harmless, and the stored value is validated as untrusted input. D21 = sessionStorage. useEncounter reuses usePokemon. BattleMenu is a roving-tabindex 2x2 over a pure moveInGrid(index, key, cols, count); Alt/Ctrl/Meta+arrow are left to the browser.
Search: fetchPokemonIndex keeps the number that was already inside every list url, and fetchAllpokemonNames now reads through it (one request, one cache, old contract intact for the Library). Rows show #id + name, filterEntries also accepts a number, and the cursor and number are aria-hidden so option names are unchanged.
Favorites: staggerSlot (capped; later arrivals take slot 0) hands position to CSS through --fav-slot; the empty state is a MessageBox invitation. "No favorites yet." changed in the same commit as its three test assertions.
Guardrails: tests/tokens.test.ts fails on an undefined var(--x) or a raw color in component CSS. preconnect hints for pokeapi.co (crossorigin, because fetch is CORS) and raw.githubusercontent.com (no crossorigin, because <img> isn't).
Bundle: +3.95 kB JS (+1.37 gzip), +1.73 kB CSS (+0.28 gzip), no new dependencies.
Deferred: recently viewed strip (needs new persistence, so R12); tray chips load artwork-size images at 32px (R12, needs a saved-data migration); two buttons named "Search" on Home; the Favorite button uses emoji hearts while the copy says ♥; ComparePage still uses status-message (R7).

10-28-2026: UI rehaul, Compare & Team

Data first. Team members persist a TeamMember (a favorite plus optional types), so old saves are valid as they are. parseStoredTeam treats localStorage as untrusted input: valid JSON of the wrong shape ({"members":"oops"}) used to crash isOnTeam, and now loads as an empty team, with the reducer’s invariants (no duplicates, at most 6) enforced at that second entrance. BACKFILL returns the same state object when there is nothing to do; useTeamBackfill fills missing types one member per effect run, sequentially, with AbortController cleanup, on the Team page only.

Compare: ComparePage is now one discriminated union (getComparePageState), drawn through FailureMessage/MessageBox, with the search kept open after a failed or rejected opponent. CompareStatRow is label-first in the HTML (grid places it visually), each value carries “higher/lower/tied” plus an aria-hidden arrow, and two decorative bars share one ruler (MAX_BASE_STAT, percentOf, now also used by StatMeter). Versus halves are re-skinned by data-type on any element, no JS theming.

Team: the party is a lead slot plus five, always MAX_TEAM slots, empty ones spoken (“Empty slot 3”), the whole card a stretched link with a separate 44px remove target. a “leaving” state, animationend plus a 600 ms fallback, focus moves to the list, removal announced. “Team full” is explained up front from team.length (reducer untouched); “Team complete!” is an event decided at click time.

what surprised me: the as PokemonDetails mock that lied about having types; a loop-shaped effect that restarted itself on every success; --theme-accent-ink (text for the accent) was used on the soft tint, giving ~1.9:1 for fighting/poison/ghost/dragon/dark, and axe missed the Stage name entirely, so I fixed it with --theme-soft-ink and a palette-wide contrast test; jsdom has no AnimationEvent and React picks the event name when react-dom loads, so the polyfill needed its own earlier setup file.

11-05-2026: UI rehaul, TCG Library

The card became a real <button> first (focus, Enter and Space for free) and carries data-rarity. getRarityRank is the one door into the rank table, so sorting and the visual tiers cannot disagree; getRarityTier maps ranks to common/rare/holo/ultra, and rarity-tiers.css is the one place a tier becomes --tier-color.
The view and the binder page live in the URL (?view=, ?page=) and are parsed at the edge: an unknown view falls back to grid, a page past the end is clamped. Toggling the view replaces history, flipping a page pushes, and a new search keeps the view and drops the page (withoutPage). Three views, one data set: TCGCardGrid, TCGCardTable (sortable columns, aria-sort, a nextTableSort cycle asc, desc, none) and TCGCardBinder (3x3 pages from a pure paginate()). LibraryNotice was extracted at the third copy, not before.
Holo: getHoloPose is pure (pointer in, shine position and tilt out). useHoloPointer writes --mx/--my/--rx/--ry straight onto the one hovered element and coalesces pointer events with requestAnimationFrame, so a mouse move never re-renders React. Common cards run no handlers and have no overlay; touch and reduced motion get the static gloss. animationsAreOff() is one shared function now (view transitions and holo). The shine moved to styles/holo.css when the card dialog became its second user.
TCGCardModal moved onto ui/Dialog (focus trap, focus return, Escape) with zoom, tilt and set/rarity chips; the old Modal had no other user and was deleted. Sort uses ui/Select.
Measured on the real page, 60 cards, headless Chromium with a faked network: 0 cards with will-change at rest, 1 while hovering; 200 mouse moves caused 800 style mutations, all on the hovered card, 0 DOM child changes (no React re-render) and 0 layouts; scrolling sat at the 60 Hz floor (median 16.7 ms) with the shine on and with it switched off. Lazy loading: all 60 images carry loading="lazy"; at 390 px wide 20 of 60 load up front. Checkpoint: grid, table and binder show the same 60 names; ?view=binder&page=3 survives a reload; Enter opens the dialog. 375/768/1440 have no horizontal scroll; new colour pairs measure 5.7:1 or better.
what surprised me: the dialog's text was invisible on its light panel, because the --color-_ aliases are fixed at :root and only the --text-_ tokens re-bind inside .surface-window (no test could see it, a screenshot did); a hook that returned { ref, handlers } was rejected by react-hooks/refs, so the caller now owns the ref; a synchronous rAF stub exposed a stale "scheduled" id, fixed with a separate boolean; at 375 px the title and controls squeezed each other until the header was allowed to wrap; and my own scare that images were not lazy was only a short desktop page that fits inside the browser's preload margin.
Deferred: filter chips (needs filter state in the URL and a decision about sorting and paging); focus after changing binder pages; a stale ?page= beyond the last page; sort not resetting the page; repeated fallback strings; checking Firefox, Safari, a real touch device and a real DevTools performance recording; before/after screenshots for the PR.

11-12-2026: UI rehaul, Juice, settings & presentation

Settings model first. Preferences now store intent (animations auto/on/off), not the OS answer frozen on the first visit, which had been saved as if it were a choice. resolveAnimations is the one resolver; the provider writes the resolved answer to <html data-motion>, so CSS, lib/motion and components agree. parseStoredPreferences treats localStorage as untrusted, field by field, and migrates the old shape on read (false → off, true → auto). Sound dropped entirely (D28). MessageBox and StatMeter stopped asking the OS themselves.
Settings dialog: a pixel-art gear in the header opens ui/Dialog with two SegmentedControls (new optional labelVisible and description via aria-describedby). It is a pure view of PreferencesContext, so it can never disagree with the Stage's pixel switch.
Organization: the Pokémon page groups controls by what they act on (sprite switches on the Stage; Collect; Explore). shiny moved down into Stage and resets per Pokémon with a key. TeamButton split into useTeamAction + TeamToggle + TeamStatus so the party-full hint spans both groups. A shared PageHeader opens every page (Compare's title is no longer hidden); a two-line credits footer is the contentinfo landmark.
404: an original pixel-art "wild 404" encounter (route sign, tall grass, "!"), drawn from text rows: toRuns run-length-encodes them (~150 rects instead of 1,248) and PixelArt renders layered, crisp SVG.
Celebrations are events, not states: counters bumped in click handlers and replayed with a key (PopIcon, ShinySparkle with outlined 7x7 stars, first favorite, D31). PokemonActions is keyed per Pokémon, so Team complete no longer reappears when you come back.
Motion: every loop uses one opt-in gate (:root[data-motion="on"]); motion-gate.test.ts parses every stylesheet and fails the build on a literal duration outside it. Measured in Chromium on every page: 0 moving elements with Animations Off. Inventory classified (D32 restates the ambient rule, D33 adds a Status tier). stylelint now covers every stylesheet; postcss declared (it was a phantom dependency).
Close-out: one page-load intro (header, main, tray; 580 ms; tokens only; once per load).
Testing Library calls every <header> a banner while Chromium and the spec don't; vi.mock fakes aren't type-checked, so incomplete fakes broke when a hook read one more field (now typed as the real context value); a "stage-idle isn't gated" claim that a browser measurement disproved; and Prettier isn't a dependency of the project at all.
Deferred to R10: pin Prettier and add a format check to CI; a Firefox, Safari and real-touch-device pass; profile the width-animated stat bars if they ever stutter.

11-21-2026: UI rehaul, B&W-1 Foundation
the vanilla port copies the final design. The class contract had gone stale (.stat-row and friends no longer exist), so it was regenerated from the tests.
Rarity: Double Rare, Rare BREAK and Promo were missing from RARITY_RANK and fell to rank 0. Tests written first (4 red), then the table.
Fonts: Archivo variable (weight and width) replaces Nunito; Jersey 10 is now --font-game, used only for game text. The two preloaded latin files are 90 + 102 kB against Nunito's 39 kB, because both axes live in one file. Preloading the italic gets re-checked with Lighthouse in B&W-8.
Tokens: the same semantic roles were rebound to five neutrals, and .on-dark uses the .surface-window pattern. Field variables are declared on :root, [data-type], because a var() inside a custom property is resolved where it is declared, so a themed half on Compare would otherwise inherit the page's sky. Flat shadows are 0 0 0 0 transparent, because none voids a comma-separated box-shadow list.

11-21-2026: UI rehaul, Primitives
Restyled every primitive in the B&W language: Button (dark / line / light / ghost plus a small size), SegmentedControl, Tabs, Toggle, Input, Select, TypeBadge (sizes, matchup multiplier), StatMeter, MessageBox as the battle dialog with a ▼ caret, and Dialog. New: SectionHeading. IconButton became its own square utility.
Pattern: the plate leans, the content doesn't. Every slanted part skews a ::before, and the focus ring is a skewed ::after. Button variants set three local variables and hover only swaps them.
Logic, tests first: multiplierText and multiplierSpoken (one fact, two forms: a glyph for eyes, words for ears); the caret is derived from "nothing left to type" instead of a state flag; SectionHeading renders <Tag> from a variable.

11-22-2026: UI rehaul, Shell
A white header: the new half-black brand mark, nav links on slanted plates (Mist wipe on hover, Ink plate for the current page), a Mist search field, party pips filled in each member's type color, and an outline gear. On phones the same nav becomes the bottom bar, and the search hides behind a disclosure button. The Backdrop and the page-load intro are gone.
Logic, tests first:

- usePartyArrival, my first "adjust state during render" hook: it pops only the pip of a member who just joined, never the party loaded with the page.
- HeaderSearch, a disclosure with aria-expanded and aria-controls, which focuses the field from an effect once it's visible.
- spriteUrlFromId, which replaced a details fetch on every arrow key.
- "No. 025" everywhere.

11-23-2026: UI rehaul, Pokémon page
The big one. Every Pokémon now appears in an encounter field: a sky in its type color, a darker ground, stripes in its second type, and a battle platform. A black slab wipes across, the sprite drops in as a silhouette and flashes into color, and a black name plate slides in with the dex number, the name, the chips, the base stat total and the four actions. Favorites became a rail of tiles under the field. On desktop the details are all visible at once; on phones they're tabs.
Logic, tests first:

- useMediaQuery with useSyncExternalStore, my first external-store hook.
- Toggles that return what they did, so the page can say it in one live line.
- evolutionCondition, which shows "Level 50" and "Dusk Stone".
- groupMatchups and formatSlug.
  What I learned: the encounter restarts by itself through one key on the inner layer, and the field must not have one, or its sky would be born with the new color and skip the swap under the slab. A test checks that the field is the same DOM node across Pokémon.

  11-23-2026: UI rehaul, Home & Compare
  Home is one encounter field: the Stage and the wipe are keyed by name, the field, the dialog and the command plate are not. A keyed plate would throw "Look for another" away mid-click and drop focus; an unkeyed live region is what makes the new greeting get announced. The dialog types line by line in CSS (clip-path in steps of the line's length), and only the keyframe covers the text.
  Logic, tests first: pickNextEncounterId (never the same Pokémon; steps to the next number instead of rolling again), rolled in the click handler because React may run updaters twice; pickForSide / swapPair (picking the other side's Pokémon swaps); useComparePageState, which remembers what was on screen so a pick or a Swap keeps the comparison up (pending, aria-busy) and keeps focus in the picker.
  Compare: two halves wearing their own data-type, each bar in the duel wearing its side's type, "+n" leads instead of arrows, a total row, a verdict live line. SearchBar ids come from useId (three on one page; this also fixes Library's duplicate ids). New .on-light scope for the white autocomplete panel inside the black band.

11-24-2026: UI rehaul, Team
The Team page is a black title band and six party cards. Each card is a small encounter field (FieldSky reused; data-type and data-type2 on the card pick its colors), then dex number, Lead tag, name, chips, base stat total and Remove.
Logic, tests first: team members save their stat total (D49); favorites don't. One rule, isIncompleteMember, decides both what the reducer may backfill and whom the backfill hook fetches next. Removing with animations off is immediate, because an animation that never runs never ends.
The card has one link, the name, stretched over the card; "Details" is decoration, so a keyboard user gets one stop per card, not two.

11-24-2026: UI rehaul, Library
The Library is a hero (the hand of three, dealt in), a sticky toolbar, and three views of the same cards: a series timeline, a six-column table, and binder spreads. One card face, HoloCard, everywhere; the button around it owns the pointer and the tilt variables inherit down.
Logic, tests first: card numbers, stages and dates; grouping by series or tier; the hand; a summary that both the hero's sentence and the Pokémon page's teaser read; card stepping by id; binder spreads that keep ?page= meaning one page (D54).
Keys did the motion again: the flipper per card, binder pages per page number, the hand per Pokémon, the grid per view and sort. The page turn stores where it was going, so Back never replays it.

11-24-2026: UI rehaul, pass and polish
Audited in a real browser, not just jsdom: 18 routes and states at three widths with axe (contrast on), a focus-ring walk, overflow and console checks; forced loading and offline states; a motion pass in three modes; 320 px, the 1000 px edge and long names.
Found and fixed: a misspelled class (lost-rout) that kept the 404's styles from ever applying; focus dropping to <body> when Next disabled itself at the end of the binder or dialog; a second banner landmark from the settings dialog's <header>; pixelated artwork in the favorites rail; 1x Compare sprites on phones; cramped Home commands at 1001-1279 px.
Finished the spec's states: loading dialog, Library Retry, dark Retry, Graphite 404, display PageHeader. Deleted seven unused primitives and the old scope and tokens.

11-24-2026: fixes after B&W-8
Evolution chains piled up because the readout and the cards teaser were siblings with the same key. React only warns about that in development; the warning was in my test output and I missed it.
A cancelled effect keeps running: the API cache never looks at the abort signal, so the hooks now check "was I cancelled?" after every await.
Pressing Enter in search could pick a suggestion for the previous text: the list lags the typing by 250 ms.
The card proxy fails when the card API sends an empty body, and it only allowed exact origins, so every Pages preview was blocked. Fixed in the worker (needs deploying) and softened in the app with one retry and a cache.

11-26-2026: retiring the vanilla app, the worker gets its own repo
R11 was going to port the Black & White design back to the vanilla app. The survey said otherwise: the vanilla app is one page with query-string navigation and none of the pages this design is made of, so a port meant rebuilding about 10,000 lines of UI for a design that already ships here, then making every future change twice. I dropped R11 (D69) and archived the vanilla app instead.
The catch was the card proxy. It lived inside the vanilla repo and that repo's CD deployed it, so archiving first would have left this app's back end impossible to redeploy. It now has its own repo, moved with its history by git subtree split, plus its first tests (16, through its HTTP contract, with fake KV and rate limiter passed in through env) and a pipeline: tests and a dry run on pull requests, deploy and a production smoke test on main. Its first deploy is also what finally shipped the D68 fixes.
Order was the lesson of the week. Deploys: switch the old deployer off before the new one on, because zero deployers for a few minutes is harmless and two means the last one wins. Shutdown: screenshots, last commit and tag, delete the site, remove its origin from the CORS list, delete secrets and revoke the token, archive. Each step only removes things nothing left depends on.

11-29-2026: Designing the collection tracker (R12, phase C0)

Started R12, the collection tracker: marking cards as owned and showing
progress per Pokémon and per set. Unlike favorites, a collection is the only copy
of its data, so it needs a real back end. I wrote a design doc before any code,

Decisions: a new TypeScript Worker in its own repo with a D1 database, a
hand-written router, and a capability token instead of accounts. No personal
data is stored, only a hash of the token. The tradeoff is that a lost code means
a lost collection. I kept quantities, made card variants a non-goal, and chose
the set's `total` over `printedTotal` so secret rares can't show "103 of 102".
