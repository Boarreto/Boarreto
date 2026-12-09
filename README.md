<div align="center">

<img src="assets/repromend.gif" width="640" alt="Animação em pixel art: um bug entra num módulo de código, o agente do ReproMend reproduz o erro num teste (RED), corrige e passa em lint, unit e contrato (GREEN) e entrega um Pull Request." />

# Olá, eu sou o Vitor Boarreto 👋

Gosto de pegar processos que vivem em planilha e transformá-los em aplicações
automatizadas, de ponta a ponta: banco de dados, API e interface.

</div>

---

## 🛡️ Em destaque: [ReproMend](https://github.com/Boarreto/repromend-case) ·

**Agentes de debug que cuidam de cada módulo do seu sistema.** Quando a aplicação
lança um erro, o agente do módulo afetado reproduz o bug num teste, corrige dentro
do escopo dele e só entrega o Pull Request depois que a correção passa na sandbox.

| Etapa | O que acontece |
| :--- | :--- |
| 🔴 **RED** | O agente escreve um teste que falha com a mesma exceção. Sem reproduzir, nada é corrigido. |
| 🟢 **GREEN** | A correção roda numa sandbox Docker isolada, com PostgreSQL efêmero: lint, teste de reprodução, testes unitários e de contrato com os módulos vizinhos. |
| 📬 **PR** | Pull Request com o teste de regressão e o patch, para revisão humana; o invariante aprendido vai para a memória do módulo. |

- **Escopo declarativo:** cada agente só enxerga e só altera os arquivos do seu módulo (`agent-scope.yaml`).
- **Self-hosted e agnóstico de modelo:** API de LLM, modelo local (Ollama) ou modo manual.
- **Painel web** com a linha do tempo de cada incidente.

Em piloto no Meada, o sistema de produção da malharia. 📄 **[Leia o case completo](https://github.com/Boarreto/repromend-case)**.<br/> **Python · FastAPI · Docker · PostgreSQL · LiteLLM**

---

## 🚀 Outros projetos

- **[Meada · Gestão da produção](https://github.com/Boarreto/meada-sys-case)** 🚧:
  sistema de produção, estoque e custos de uma malharia, com apontamento em
  tempo real, tablets offline e integração com marketplaces (Next.js + FastAPI +
  PostgreSQL). Código privado; o repositório traz o case, atualizado a cada
  fase concluída.
- **[Sistema de RH](https://github.com/Boarreto/sistema-rh-case)**: sistema
  interno que substituiu as planilhas do RH de uma malharia. Código privado;
  o repositório traz o case com funcionalidades, arquitetura e telas com dados
  fictícios.
- **[Estoque de maquininhas (POS)](https://github.com/Boarreto/estoque-maquinas-case)**:
  controle de estoque de POS integrado à API do painel do recebedor de
  pagamentos (Next.js + Supabase).
- **[Guitarra Herói](https://github.com/Boarreto/Guitarra-Heroi-1.8)**: jogo de
  ritmo em Python, desenvolvido na faculdade (POO).

---

## 🛠️ Stack

<p>
  <img alt="Python" title="Python" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/python/python-original.svg" />&nbsp;
  <img alt="FastAPI" title="FastAPI" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/fastapi/fastapi-original.svg" />&nbsp;
  <img alt="TypeScript" title="TypeScript" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/typescript/typescript-original.svg" />&nbsp;
  <img alt="Next.js" title="Next.js" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/nextjs/nextjs-original.svg" />&nbsp;
  <img alt="React" title="React" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/react/react-original.svg" />&nbsp;
  <img alt="Tailwind CSS" title="Tailwind CSS" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/tailwindcss/tailwindcss-original.svg" />&nbsp;
  <img alt="PostgreSQL" title="PostgreSQL" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/postgresql/postgresql-original.svg" />&nbsp;
  <img alt="Supabase" title="Supabase" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/supabase/supabase-original.svg" />&nbsp;
  <img alt="Docker" title="Docker" width="36" src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/docker/docker-original.svg" />
</p>

**Front-end:** Next.js · React · TypeScript · Tailwind CSS · PWA<br/>
**Back-end:** Python · FastAPI · SQLAlchemy · Alembic · Next.js (Server Actions)<br/>
**Banco e infra:** PostgreSQL · Supabase · Docker · Docker Compose<br/>
**Qualidade:** pytest · Vitest · Playwright · GitHub Actions · gitleaks<br/>
**Dados:** SQL · DBeaver · noções de conciliação via arquivos EDI<br/>
**Outros:** integrações com APIs REST · uso de agentes de IA no desenvolvimento

(e estudando .NET e C# desenvolvendo sistema de academia)

---

## 💼 Experiência

Suporte técnico em uma malharia, onde criei o sistema de RH que
substituiu as planilhas e desenvolvo, como único desenvolvedor, o sistema de
gestão da produção, estoque e custos. Antes, analista de suporte numa
sub-adquirente de meios de pagamento.

📄 **Trajetória completa em [experiencia-profissional](https://github.com/Boarreto/experiencia-profissional).**
