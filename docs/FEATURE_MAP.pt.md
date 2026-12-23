# Mapa de funcionalidades — PAP Gym (Spump)

> Inventário completo do projeto: cada funcionalidade, onde vive no código, que tabelas toca e o seu estado. Base para regressar ao projeto e planear melhorias. Versão inglesa: [FEATURE_MAP.md](FEATURE_MAP.md). Relacionado: [ARCHITECTURE.pt.md](ARCHITECTURE.pt.md) · [SETUP.pt.md](SETUP.pt.md) · [ADR 0001](adr/0001-wpf-mvvm-navigation-direct-sql.pt.md).

## Legenda de estado

| Símbolo | Significado |
|---|---|
| ✅ | Implementada e funcional |
| ⚠️ | Implementada com defeito conhecido (ver «Issues por funcionalidade») |
| 🔲 | Existe no diagrama da BD mas não tem código |

## 1. Mapa do projeto

```
pap-gym/
├── spump/                        [App desktop WPF, C# .NET Framework 4.8]
│   └── spump/
│       ├── App.xaml              Roteamento MVVM: DataTemplate por ViewModel
│       ├── MainWindow.xaml(.cs)  Shell: menu lateral + ContentControl
│       ├── BD.cs                 Ligação MySQL (root@localhost/gym, GYM_DB_PASSWORD)
│       ├── Core/                 ObeservableObject (INotifyPropertyChanged), RelayCommand
│       ├── MVM/ViewModel/        MainViewModel (navegação) + 8 cascas vazias
│       ├── MVM/View/             20 views (listas, formulários BD*, ecrãs Ver*)
│       └── Theme/, Images/       Estilos e imagens de exercícios
├── site/                         [Site estático: index.html, Register.html, style.css]
├── img/                          Screenshots (App/, BD/), diagramas, anexos
└── docs/                         ARCHITECTURE, SETUP, ADR 0001, este mapa
```

## 2. Mapa de funcionalidades (app)

### 2.1 Shell e navegação
| Funcionalidade | Ficheiro(s) | Estado |
|---|---|---|
| Menu lateral → troca de view via `CurrentView` | `MainWindow.xaml`, `MVM/ViewModel/MainViewModel.cs`, `App.xaml` | ✅ |
| Fechar janela | `MainWindow.xaml.cs` | ✅ |
| Atalhos da Home (abrir VerPlanos, VerAulas, Info, BDReservas em janelas próprias) | `MVM/View/HomeView.xaml.cs` | ✅ |

### 2.2 CRUD por entidade (lista + pesquisa + formulário de edição)
| Entidade | Lista/pesquisa | Formulário | Tabelas | Estado |
|---|---|---|---|---|
| Clientes | `MVM/View/ClientesView.xaml.cs` | `BDClientes.xaml.cs` | `clientes` | ⚠️ |
| Professores | `ProfessoresView.xaml.cs` | `BDProfessores.xaml.cs` | `professores` | ⚠️ |
| Salas | `SalasView.xaml.cs` | `BDSalas.xaml.cs` | `salas` | ⚠️ |
| Modalidades | `ModalidadesView.xaml.cs` | `BDModalidades.xaml.cs` | `modalidades` | ⚠️ |
| Exercícios | `ExerciciosView.xaml.cs` | `BDExercicios.xaml.cs` | `exercicios` | ⚠️ |

⚠️ comum a todos: SQL por concatenação (injection), uma conexão por ecrã, erros só via `MessageBox`.

### 2.3 Aulas de grupo
| Funcionalidade | Ficheiro | Tabelas | Estado |
|---|---|---|---|
| Agendar aula (sala/professor/modalidade/data/hora; só oferece salas livres nesse slot) | `MVM/View/AulasGrupoView.xaml.cs`, `BDAulasDeGrupo.xaml.cs` | `aulagrupo`, `salas`, `professores`, `modalidades` | ⚠️ |
| Editar aula | `BDAulasDeGrupo.xaml.cs` | `aulagrupo` | ⚠️ |
| Reservar inscrição (verifica limite da sala com contador **em memória**) | `BDReservas.xaml.cs` | `clientesporaula`, `aulagrupo`, `salas` | ⚠️ overbooking possível |
| Consultar aulas por data (join sala+professor+modalidade) | `VerAulas.xaml.cs` | `aulagrupo` + 3 | ✅ |

### 2.4 Planos de treino
| Funcionalidade | Ficheiro | Tabelas | Estado |
|---|---|---|---|
| Criar plano (nome partilhado por N linhas; `quantidade` = constante 7) | `BDPlanoTreino.xaml.cs` | `planos`, `exercicios` | ⚠️ |
| Editar plano (`UPDATE ... WHERE nome=...` renomeia todas as linhas) | `BDPlanoTreino.xaml.cs` | `planos` | ⚠️ |
| Ver exercícios de um plano | `VerPlanos.xaml.cs` | `planos`, `exercicios` | ✅ |
| Ver detalhe de exercício num plano | `VerExercicios.xaml.cs` | `planos`, `exercicios` | ✅ |

### 2.5 Sem código (só na BD)
| Funcionalidade | Tabela(s) | Estado |
|---|---|---|
| Músculos por exercício | `musculos`, `musculosporexercicios` | 🔲 |
| Exercícios por plano (tabela-ponte alternativa) | `exerciciosporplano` | 🔲 |
| Faturação/preços (`modalidades.valor` nunca é mostrado) | `modalidades` | 🔲 parcial |

### 2.6 Transversal (app)
| Funcionalidade | Estado | Nota |
|---|---|---|
| Login / perfis de utilizador | ❌ ausente | App abre direto para o menu |
| Validação de formulários | ❌ ausente | Campos vazios chegam à BD |
| Transações | ❌ ausente | Múltiplos `ExecuteNonQuery` sem rollback |
| Logging | ❌ ausente | Só `MessageBox` |
| Testes / CI | ⚠️ parcial | O CI constrói a imagem Linux; sem projeto de testes |
| Schema reproduzível | ❌ ausente | Sem `schema.sql`; reconstruído em `SETUP.pt.md` |

## 3. Mapa de funcionalidades (site)

| Funcionalidade | Ficheiro | Estado |
|---|---|---|
| Landing page (carousel, serviços, modalidades, media, contactos) | `site/index.html`, `style.css` | ✅ estático |
| Formulário de registo | `site/Register.html` | ⚠️ sem `action`: submeter não faz nada |
| Login/Logout no menu | `site/index.html` | 🔲 links `#` vazios |
| Navegação interna (Serviços, Modalidades, Contactos) | `site/index.html` | 🔲 links `#` vazios |
| Logo via CDN do Discord | `site/index.html` | ⚠️ link externo frágil |

## 4. Mapa de dependências

```
Views (code-behind) ──SQL──> BD.cs ──> MySQL gym
   │                              ├── clientes, professores, salas, modalidades
   │                              ├── exercicios, planos
   │                              └── aulagrupo, clientesporaula
MainViewModel ──CurrentView──> App.xaml DataTemplates ──> 8 views
HomeView ──janelas──> VerPlanos, VerAulas, Info, BDReservas
Site ──(independente, sem backend)──> nada
```

Regra de ouro para mudanças: tocar numa view afeta só essa entidade; tocar em `BD.cs` ou no schema afeta tudo; o site é independente do app.

## 5. Roadmap sugerido (por ordem de impacto)

| Fase | Melhoria | Funcionalidades afetadas | Esforço |
|---|---|---|---|
| 1 | `schema.sql` reproduzível + constraints (PK/FK/UNIQUE, capacity > 0) | todas; reproduzibilidade | S |
| 2 | Queries parametrizadas em todas as views (mata a injection) | 2.2, 2.3, 2.4 | M |
| 3 | Reserva com transação + re-verificação do limite na BD (acaba o overbooking) | 2.3 `BDReservas` | M |
| 4 | Corrigir site: `action` do form, links do menu, logo local | site | S |
| 5 | Mover dados/comandos dos code-behinds para os ViewModels (`ObservableCollection`) | 2.2, 2.3, 2.4 | L |
| 6 | Login + perfis (admin/recepcionista) | transversal | M |
| 7 | Ativar tabelas órfãs: músculos por exercício na ficha do exercício | 2.5 | M |
| 8 | Testes (repositório de dados testável após a fase 5) + CI | transversal | L |
| 9 | Build reproduzível: referência NuGet restaurável, README 4.8, falha explícita de `GYM_DB_PASSWORD` | transversal | S |
| 10 | Validação de formulários + logging em ficheiro | transversal | S |

Critério de conclusão de cada fase: a app compila e arranca contra um MySQL limpo criado pelo `schema.sql`, e as funcionalidades ⚠️ da fase passam a ✅.