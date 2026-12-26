# CloudTasks — Desenvolvimento e infraestrutura AWS

Aplicação de tarefas usada como laboratório de entrega de software: desenvolvimento web, API, banco de dados, contêineres, infraestrutura e automação de implantação.

**React · TypeScript · Node.js · PostgreSQL · Docker · AWS · LocalStack**

[Execução e estado técnico](docs/LABORATORIO.md) · [Arquitetura](docs/ARCHITECTURE.md) · [CI/CD](docs/CI-CD.md) · [Segurança](SECURITY.md) · [Licença MIT](LICENSE)

## Objetivo

Demonstrar como uma aplicação é construída, testada e entregue com rastreabilidade entre código, imagem e implantação. O projeto combina uma aplicação full stack com scripts de infraestrutura, verificações isoladas e evidências de execução.

**Responsável pelo projeto e manutenção: Fernanda Barros — [@fernetone](https://github.com/fernetone).**

## Competências demonstradas

| Área | Implementação no repositório |
| --- | --- |
| Desenvolvimento | Interface React/TypeScript, API Express e persistência PostgreSQL |
| Contêineres | Imagens Docker, Compose e verificações de saúde |
| Infraestrutura | Laboratório com ECR, ECS, balanceamento, banco e Secrets Manager emulados |
| Automação de entrega | CodePipeline, CodeBuild e implantação rastreável em laboratório |
| Estratégias de implantação | Rolling e adaptador Blue/Green local, com verificações e rollback |
| Qualidade | Lint, testes, build e regressões PowerShell no GitHub Actions |

## Arquitetura e limites

```mermaid
flowchart TD
    A["Código e artefatos de origem"] --> B["CodePipeline e CodeBuild"]
    B --> C["Imagem Docker no ECR"]
    C --> D["Serviço ECS no laboratório"]
    D --> E["ALB e aplicação com PostgreSQL"]
```

O ambiente executável usa **LocalStack e Docker Desktop**. A arquitetura AWS é o alvo de referência; ela não significa que todos os componentes tenham sido implantados ou homologados em uma conta AWS real.

| Aspecto | Estado documentado |
| --- | --- |
| Aplicação, banco e contêineres | Implementação no repositório, com testes e configuração local |
| CI/CD | Execuções de laboratório registradas na documentação de evidências |
| Blue/Green | Adaptador local explícito; não equivale à homologação de um controlador AWS nativo |
| CloudFront e demais etapas | Estado e limitações registrados no roadmap e nos documentos técnicos |
| Serviço público de produção | O CRUD de demonstração não implementa autenticação de usuários para esse uso |

A documentação mantém os resultados positivos, as tentativas reprovadas e as limitações de cada execução. Consulte [o guia do laboratório](docs/LABORATORIO.md) para os detalhes e comandos operacionais.

## Executar a aplicação

Requisitos: Docker com Compose. Para desenvolvimento sem contêineres, Node.js 24 e npm.

```powershell
docker compose up --build
```

- Aplicação: http://localhost:3000/
- Saúde da API e conexão com o banco: http://localhost:3000/health

As credenciais do Compose são exemplos públicos de desenvolvimento. Use dados fictícios e um ambiente controlado; não reutilize esses valores em produção.

## Verificações de código

```powershell
npm ci
npm run verify
```

O comando executa lint, testes e build. O pipeline existente na aba **Actions** também verifica o build Docker e as regressões isoladas dos scripts PowerShell.

A execução desses testes não provisiona uma conta AWS real nem comprova a configuração de um laboratório LocalStack. As verificações da infraestrutura e as evidências ficam separadas.

## Navegar pelo projeto

| Caminho | Conteúdo |
| --- | --- |
| `apps/web/` | Interface da aplicação |
| `apps/api/` | API, validação e persistência |
| `scripts/localstack/` | Preparação e verificação do laboratório |
| `scripts/tests/` | Regressões da automação e do Blue/Green |
| `docs/` | Arquitetura, decisões, evidências e limites |
| `.github/workflows/` | Integração contínua |

## Segurança e licença

Credenciais de provedores, estado do laboratório, logs brutos e dados reais não fazem parte da demonstração pública. Consulte [SECURITY.md](SECURITY.md) antes de executar ou publicar uma instância.

O projeto é distribuído sob a [licença MIT](LICENSE). Publicar o código não disponibiliza o ambiente pessoal de execução nem seus dados.
