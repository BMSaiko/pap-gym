# Feature map — PAP Gym (Spump)

> Complete project inventory: every feature, where it lives in the code, which tables it touches and its status. The base for coming back to the project and planning improvements. Portuguese version: [FEATURE_MAP.pt.md](FEATURE_MAP.pt.md). Related: [ARCHITECTURE.md](ARCHITECTURE.md) · [SETUP.md](SETUP.md) · [ADR 0001](adr/0001-wpf-mvvm-navigation-direct-sql.md).

## Status legend

| Symbol | Meaning |
|---|---|
| ✅ | Implemented and working |
| ⚠️ | Implemented with a known defect (see «Issues per feature») |
| 🔲 | Exists in the database diagram but has no code |

## 1. Project map

```
pap-gym/
├── spump/                        [WPF desktop app, C# .NET Framework 4.8]
│   └── spump/
│       ├── App.xaml              MVVM routing: one DataTemplate per view model
│       ├── MainWindow.xaml(.cs)  Shell: side menu + ContentControl
│       ├── BD.cs                 MySQL connection (root@localhost/gym, GYM_DB_PASSWORD)
│       ├── Core/                 ObeservableObject (INotifyPropertyChanged), RelayCommand
│       ├── MVM/ViewModel/        MainViewModel (navigation) + 8 empty shells
│       ├── MVM/View/             20 views (lists, BD* forms, Ver* screens)
│       └── Theme/, Images/       Styles and exercise pictures
├── site/                         [Static site: index.html, Register.html, style.css]
├── img/                          Screenshots (App/, BD/), diagrams, attachments
└── docs/                         ARCHITECTURE, SETUP, ADR 0001, this map
```

## 2. Feature map (app)

### 2.1 Shell and navigation
| Feature | File(s) | Status |
|---|---|---|
| Side menu → view switching via `CurrentView` | `MainWindow.xaml`, `MVM/ViewModel/MainViewModel.cs`, `App.xaml` | ✅ |
| Close window | `MainWindow.xaml.cs` | ✅ |
| Home shortcuts (open VerPlanos, VerAulas, Info, BDReservas as separate windows) | `MVM/View/HomeView.xaml.cs` | ✅ |

### 2.2 Per-entity CRUD (list + search + edit form)
| Entity | List/search | Form | Tables | Status |
|---|---|---|---|---|
| Clients | `MVM/View/ClientesView.xaml.cs` | `BDClientes.xaml.cs` | `clientes` | ⚠️ |
| Teachers | `ProfessoresView.xaml.cs` | `BDProfessores.xaml.cs` | `professores` | ⚠️ |
| Rooms | `SalasView.xaml.cs` | `BDSalas.xaml.cs` | `salas` | ⚠️ |
| Modalities | `ModalidadesView.xaml.cs` | `BDModalidades.xaml.cs` | `modalidades` | ⚠️ |
| Exercises | `ExerciciosView.xaml.cs` | `BDExercicios.xaml.cs` | `exercicios` | ⚠️ |

Shared ⚠️: SQL built by concatenation (injection), one connection per screen, errors only via `MessageBox`.

### 2.3 Group classes
| Feature | File | Tables | Status |
|---|---|---|---|
| Schedule a class (room/teacher/modality/date/hour; only offers rooms free in that slot) | `MVM/View/AulasGrupoView.xaml.cs`, `BDAulasDeGrupo.xaml.cs` | `aulagrupo`, `salas`, `professores`, `modalidades` | ⚠️ |
| Edit a class | `BDAulasDeGrupo.xaml.cs` | `aulagrupo` | ⚠️ |
| Enrol a client (checks room limit with an **in-memory** counter) | `BDReservas.xaml.cs` | `clientesporaula`, `aulagrupo`, `salas` | ⚠️ overbooking possible |
| View classes by date (join room+teacher+modality) | `VerAulas.xaml.cs` | `aulagrupo` + 3 | ✅ |

### 2.4 Training plans
| Feature | File | Tables | Status |
|---|---|---|---|
| Create a plan (name shared by N rows; `quantidade` = constant 7) | `BDPlanoTreino.xaml.cs` | `planos`, `exercicios` | ⚠️ |
| Edit a plan (`UPDATE ... WHERE nome=...` renames every row) | `BDPlanoTreino.xaml.cs` | `planos` | ⚠️ |
| View a plan's exercises | `VerPlanos.xaml.cs` | `planos`, `exercicios` | ✅ |
| View an exercise detail inside a plan | `VerExercicios.xaml.cs` | `planos`, `exercicios` | ✅ |

### 2.5 No code (database only)
| Feature | Table(s) | Status |
|---|---|---|
| Muscles per exercise | `musculos`, `musculosporexercicios` | 🔲 |
| Exercises per plan (alternative link table) | `exerciciosporplano` | 🔲 |
| Billing/prices (`modalidades.valor` is never shown) | `modalidades` | 🔲 partial |

### 2.6 Cross-cutting (app)
| Feature | Status | Note |
|---|---|---|
| Login / user roles | ❌ missing | App opens straight into the menu |
| Form validation | ❌ missing | Empty fields reach the database |
| Transactions | ❌ missing | Multiple `ExecuteNonQuery` calls without rollback |
| Logging | ❌ missing | Only `MessageBox` |
| Tests / CI | ⚠️ partial | CI builds the Linux image; no test project |
| Reproducible schema | ❌ missing | No `schema.sql`; reconstructed in `SETUP.md` |

## 3. Feature map (site)

| Feature | File | Status |
|---|---|---|
| Landing page (carousel, services, modalities, media, contacts) | `site/index.html`, `style.css` | ✅ static |
| Registration form | `site/Register.html` | ⚠️ no `action`: submitting does nothing |
| Login/Logout in the menu | `site/index.html` | 🔲 empty `#` links |
| Internal navigation (Services, Modalities, Contacts) | `site/index.html` | 🔲 empty `#` links |
| Logo via Discord CDN | `site/index.html` | ⚠️ fragile external link |

## 4. Dependency map

```
Views (code-behind) ──SQL──> BD.cs ──> MySQL gym
   │                              ├── clientes, professores, salas, modalidades
   │                              ├── exercicios, planos
   │                              └── aulagrupo, clientesporaula
MainViewModel ──CurrentView──> App.xaml DataTemplates ──> 8 views
HomeView ──windows──> VerPlanos, VerAulas, Info, BDReservas
Site ──(independent, no backend)──> nothing
```

Golden rule for changes: touching a view affects only that entity; touching `BD.cs` or the schema affects everything; the site is independent of the app.

## 5. Suggested roadmap (in impact order)

| Phase | Improvement | Features affected | Effort |
|---|---|---|---|
| 1 | Reproducible `schema.sql` + constraints (PK/FK/UNIQUE, capacity > 0) | all; reproducibility | S |
| 2 | Parameterized queries in every view (kills the injection) | 2.2, 2.3, 2.4 | M |
| 3 | Enrolment with a transaction + limit re-check in the database (ends overbooking) | 2.3 `BDReservas` | M |
| 4 | Fix the site: form `action`, menu links, local logo | site | S |
| 5 | Move data/commands from code-behinds into the view models (`ObservableCollection`) | 2.2, 2.3, 2.4 | L |
| 6 | Login + roles (admin/receptionist) | cross-cutting | M |
| 7 | Activate orphan tables: muscles per exercise on the exercise form | 2.5 | M |
| 8 | Tests (data repository testable after phase 5) + CI | cross-cutting | L |
| 9 | Reproducible build: restorable NuGet reference, README 4.8, explicit `GYM_DB_PASSWORD` failure | cross-cutting | S |
| 10 | Form validation + file logging | cross-cutting | S |

Done criterion per phase: the app compiles and starts against a clean MySQL created from `schema.sql`, and the phase's ⚠️ features become ✅.