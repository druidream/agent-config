# Sasurai Commit Conventions

- Write commit messages in English.
- Subject format: `Scope: imperative summary` (50 characters or fewer total, no trailing period, no `feat:` / `fix:` type prefixes).
- Use normal punctuation in the body for non-obvious intent and tradeoffs.
- Use **exactly one** Scope from the active repository's closed set below. For cross-cutting changes, split commits or pick the primary Scope and mention the rest in the body.
- Do not use `Rules` or `Docs` for runtime or gameplay changes that also touch documentation.
- If no Scope fits, **stop and ask**. Do not invent prefixes; changing a Scope set requires explicit user approval and a separate `Rules:` update.
- Include exactly one `Co-authored-by: Agent (Model) <email>` trailer using the committing agent's identity and a single-word model name.

## Client Scopes (`sasurai`)

| Scope | Covers |
|-------|--------|
| `Battle` | Combat timeline, presenter, battle commands/HUD, `BattleRepository` and `M` stream projection |
| `Map` | Progressive map, floor/tile rendering, minimap, field BGM, walk/warp/ground-item visuals |
| `Char` | Character appearance, status/BP panels, party presentation, `CharRepository` |
| `Pet` | Pet status/BP/stand animation, pet panels, `PetRepository` |
| `Item` | Inventory/bag slots, equipment icons, ground item pickup/drop UI, `ItemRepository` |
| `Skill` | Skill/tech lists, field skill UI, `SkillRepository` |
| `NPC` | Dialogue, native service windows (shop, doctor, healer, teacher), map NPC layer, `NpcRepository` |
| `Address` | Address book and guild tab (`AddressRepository`) |
| `Anime` | CG graphics/palette decoding, `AnimePlayer`, sprite pivots, frame SE and audio (`Sasurai.CG`, `ToolChain/Graphics`) |
| `UI` | Shared UI framework and cross-panel widgets (window drag/layout/sizing, tabs, hover frames/hints, shared bars/digits, HUD shell/chat); domain feature logic stays in its gameplay Scope |
| `Network` | Client login/boot connection, `SessionClient`/`SessionTransport`, shared protocol decoding, `com.sasurai.contracts` sync |
| `Build` | Unity `PlayerSettings`, `.asmdef`/packages, URP/platform settings, project build/editor infrastructure (domain DevTools use their gameplay Scope) |
| `Docs` | `docs/`, `README.md`, and prose documentation with no runtime code |
| `Rules` | `AGENTS*`, `.agents/`, and agent configuration |
| `Test` | Cross-cutting EditMode/PlayMode test harnesses and shared fixtures |

## Server Scopes (`sasurai-server`)

| Scope | Covers |
|-------|--------|
| `Gmsv` | Native `gmsv` table/text parsing, charset encoding, reference format readers (`src/domain/gmsv`) |
| `Battle` | `src/domain/battle`, `BattleSession`, `BattleAdapter`, `B`/`M`/`RS` protocol alignment |
| `Map` | Native LS2MAP loading, `.dat` conversion, ground item rules, `MovementSession`, warps and encounters |
| `Char` | Character creation/stats/BP/equipment/appearance/fever/titles/jobs (`src/domain/char`, `src/domain/job`), online party sync, `CharacterSession` |
| `Pet` | Pet definitions, growth, loyalty, capture, `PetAdapter` (`src/domain/pet`) |
| `Item` | Item catalog, inventory moves, ground drops/pickups, durability (`src/domain/item`, `ItemSession`, `GroundItemSession`) |
| `Skill` | Skill/tech tables, recipes, field skill rules (`src/domain/skill`, `SkillAdapter`) |
| `NPC` | Event/Windowman compiler and interpreter, shops/bank/doctor/healer/teacher/employment (`src/domain/npc`, `NpcSession.*`) |
| `Address` | Address book, mail, and social protocol/sessions |
| `Server` | Host startup and `setup.cf`, connection/online session lifecycle, `src/contracts` framing, `src/application`, PostgreSQL persistence (`src/persistence.postgres`, `sql/`), GM dispatch, publish config |
| `Docs` | `docs/`, `README.md`, and protocol documentation (`docs/protocols/`) |
| `Rules` | `AGENTS*`, `tests/AGENTS.md`, `.agents/`, and agent configuration |
| `Test` | Test suite projects (`Domain`, `Host`, `Content`, `Persistence`, `Regression.slnx`) and shared fixtures |
