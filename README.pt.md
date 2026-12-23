# PAP Gym (Spump)

[🇬🇧 English](README.md) · 🇵🇹 Português

> Gestão de ginásio: aplicação desktop WPF e website promocional.

| | |
|---|---|
| **Contexto** | Curso profissional (PAP) — projeto final |
| **Ano** | 2021/22 |
| **Equipa** | Projeto final (PAP), 12.º ano |
| **Stack** | C# · .NET Framework 4.8 · WPF/XAML (MVVM) · MySQL · HTML · CSS |

![Ecrã inicial da aplicação](img/App/homePage.PNG)

| Aulas de grupo | Plano de treino |
|---|---|
| ![Lista de aulas de grupo](img/App/aulasView.PNG) | ![Exercícios de um plano de treino](img/App/VerPlanos.PNG) |

## O que este projeto demonstra
- Arquitetura de aplicação desktop com **MVVM** em WPF.
- Modelação relacional em MySQL (clientes, professores, salas, modalidades, exercícios, aulas) com diagramas em `img/`.
- Entrega ponta a ponta: aplicação, base de dados, website e ecrãs documentados.

## Funcionalidades
- Gestão de clientes, professores, salas, modalidades, exercícios e aulas de grupo.
- Edição de planos de treino; consulta das aulas do dia e dos horários.
- Landing page estática HTML/CSS com formulário de registo (`site/`).
- Capturas de todos os ecrãs e diagramas da base de dados em `img/`.

## Estrutura
| Caminho | Conteúdo |
|---|---|
| `spump/` | Solução WPF (Visual Studio) |
| `site/` | Website promocional |
| `linux/` | Configuração Docker para correr a app em Linux |
| `img/` | Capturas, diagramas de BD, anexos |

## Execução

### Linux (Docker)
```sh
docker compose -f linux/compose.yaml up --build
```

Corre a aplicação verdadeira em Wine com uma base de dados MySQL cheia de dados fictícios. Detalhes em [Setup](docs/SETUP.pt.md#linux-docker).

### Windows
1. Criar uma base de dados MySQL `gym` em `localhost` (esquema nos anexos).
2. Abrir `spump/spump.sln` no Visual Studio, restaurar os pacotes NuGet e executar.
3. A password é lida da variável de ambiente `GYM_DB_PASSWORD` (`spump/spump/BD.cs`).

## Notas
- Os textos da interface estão em português.

## Documentação

- [Capturas, ícones e anexos](img/)
- [Arquitetura, modelo de dados e problemas conhecidos](docs/ARCHITECTURE.pt.md)
- [Setup e resolução de problemas](docs/SETUP.pt.md)
- [ADR 0001 — WPF, navegação MVVM, SQL direto](docs/adr/0001-wpf-mvvm-navigation-direct-sql.pt.md)
- [Mapa de funcionalidades e roadmap de melhorias](docs/FEATURE_MAP.pt.md)
