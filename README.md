<!-- GitHub profile README · pazos-dev/pazos-dev -->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:09090B,45:312E81,100:06B6D4&height=190&section=header&text=Luis%20Pazos&fontSize=52&fontColor=FFFFFF&fontAlignY=39&desc=Full-Stack%20Developer%20%7C%20Software%20Architecture&descAlignY=60&descSize=17" width="100%" alt="Luis Pazos — Full-Stack Developer and Software Architecture" />

  # Building software that stays maintainable as it grows.

  **Full-Stack Developer · Backend & Domain Engineering · AI-Assisted Software Development**

  Based in Montevideo, Uruguay · Open to local and remote opportunities

  [LinkedIn](https://www.linkedin.com/in/luis-pazos) · [Email](mailto:luis.pazos.dev@gmail.com) · [Public repositories](https://github.com/pazos-dev?tab=repositories)
</div>

## About me

I'm Luis Pazos, a full-stack developer with a background in Computer Engineering at CUJAE and professional experience in IT infrastructure and technical support.

My work focuses on building business applications, reusable domain engines and developer tools. I enjoy solving problems across the entire stack, from database consistency and business rules to accessible, maintainable user interfaces.

I approach software architecture as a practical engineering discipline: clear boundaries, explicit contracts, testable behavior and trade-offs justified by actual requirements.

## Selected projects

### Public repositories

| Project | What it does | Focus |
| --- | --- | --- |
| [Contability Core](https://github.com/pazos-dev/contability-core) | Embeddable accounting engine with accounts, journals, accounting periods and monetary operations. | TypeScript, domain modeling, transactions |
| [Inventory](https://github.com/pazos-dev/inventory) | Reusable inventory engine, designed around stock operations and independently packaged extensions. | TypeScript, inventory consistency, modularity |
| [Catalog](https://github.com/pazos-dev/catalog) | Catalog engine for articles, categories, attributes, variants, SKUs and compatibility. | TypeScript, domain rules, persistence ports |
| [Architecture IDE](https://github.com/AndyTechnologies/architecture-ide) | Collaborative open-source project for visualizing and understanding software structure through static analysis and architectural graphs. | Rust, Tree-sitter, architecture visualization |
| [Pragmatic Engineering](https://github.com/pazos-dev/pragmatic-engineering) | My engineering standard and reusable instructions for AI coding agents, with architectural constraints, testing and review practices. | Agent workflows, TDD, code quality |
| [BEIM System](https://github.com/pazos-dev/Beim-System) | Multiplatform TypeScript monorepo exploring shared domain packages, web, desktop and mobile applications. | React, Electron, React Native, PostgreSQL |
| [Portfolio](https://github.com/pazos-dev/porfolio) | Personal developer website under development, built with a pixel-art visual identity. | Astro, React, Tailwind CSS |

### Private projects — active development

| Project | Scope |
| --- | --- |
| **System-Tech** · Private | Business management software for mobile phone repair shops. Covers operational workflows such as repair management, inventory and sales. |
| **Engines** · Private | A monorepo consolidating reusable inventory, catalog and accounting engines, with identity and authorization as an additional area of development. Focused on integration, independent cores, persistence adapters and automated verification. |

The standalone public engine repositories represent earlier stages of the work now being consolidated in the private monorepo. Projects are at different stages of development; their inclusion here does not imply production readiness.

Some of my most substantial ongoing work is in private repositories. I describe their purpose and technical focus here without exposing proprietary source code, business data or internal implementation details.

## How I engineer software

- **Architecture:** Clean Architecture, SOLID, domain modeling, dependency injection, ports and adapters, CQRS where appropriate.
- **Backend:** explicit business invariants, transactional consistency, idempotency, concurrency control and relational data modeling.
- **Frontend:** component composition, separation of UI and behavior, typed contracts and predictable state management.
- **Quality:** test-driven development, unit and integration testing, code reviews, CI and reproducible builds.
- **Project management:** documented requirements, architectural decisions, bounded tasks, Git branches and pull requests. I favor incremental delivery over speculative abstractions.

## AI-assisted engineering

I use AI as part of a controlled software engineering workflow, not as a substitute for understanding the system or owning its design.

My workflow uses coding agents, including **Gentle Shell and Gentle AI**, with repository-specific instructions, reusable skills and structured project context.

```mermaid
flowchart LR
    A["Requirements & design"] --> B["Scoped tasks"]
    B --> C["Agent implementation"]
    C --> D["Tests & CI"]
    D --> E["Human review"]
    E --> F["Merge"]
    E -->|Changes needed| C
```

- I define the requirements, domain rules, architecture and acceptance criteria.
- Agents inspect the existing code, follow project instructions and implement scoped changes.
- I use tests, static checks and review to verify behavior and catch architectural regressions.
- I retain responsibility for technical decisions, security boundaries and what gets merged.

My public [Pragmatic Engineering](https://github.com/pazos-dev/pragmatic-engineering) repository documents the standards I use to guide this process.

> AI can accelerate implementation. Engineering judgment determines what should be built and whether it is correct.

## Technical toolbox

| Area | Technologies |
| --- | --- |
| Languages | TypeScript, JavaScript; Rust in collaborative tooling projects |
| Frontend | React, TanStack ecosystem, Astro, Tailwind CSS, Vite, Zustand |
| Backend | Node.js, NestJS, Express, REST APIs |
| Data | PostgreSQL, MySQL, Prisma, Drizzle |
| Testing & delivery | Vitest, Playwright, GitHub Actions, Docker, Git |
| Development environment | Linux, pnpm, monorepos, AI coding agents |

## Let's connect

I'm interested in software development opportunities, particularly full-stack and backend engineering, and collaborations on developer tooling and reusable business systems.

**[LinkedIn](https://www.linkedin.com/in/luis-pazos)** · **[Email me](mailto:luis.pazos.dev@gmail.com)** · **[GitHub](https://github.com/pazos-dev)**

<div align="center">
  <sub>Understand the problem. Design the boundaries. Verify the behavior.</sub>
</div>
