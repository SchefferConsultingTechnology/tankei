# Estudo de hospedagem: custos do Render e alternativas

- **Data:** 2026-11-18
- **Situação:** estudo. Os preços vêm da documentação do Render e de comparativos de 2026; **confira nas páginas oficiais antes de contratar**. Vira decisão (ADR) na ida para a homologação e para a produção.
- **Relacionado:**
  - ADR 0016 (hospedagem de testes), ADR 0026 (armazenamento de imagens);
  - ADR 0036 (homologação com banco novo), ADR 0044 (domínio);
  - estudo de viabilidade (`2026-11-viabilidade-e-precos.md`), que estima a infraestrutura em R$ 300 a 800 por mês.
- **Câmbio usado:** US$ 1 ≈ R$ 5,50.

## Ponto de partida

| Peça | Onde está hoje | Plano |
|---|---|---|
| API (NestJS) | Render, Oregon (EUA) | gratuito: dorme após 15 min, e as rotinas agendadas não rodam enquanto dorme |
| Portal, admin, site de teste, site oficial | Render, sites estáticos | gratuitos |
| Banco (PostgreSQL + PostGIS) | Supabase, us-west-2 (EUA) | gratuito: pausa após 7 dias sem uso, limite de 500 MB |
| Imagens | Supabase Storage (S3) | gratuito |

O problema imediato: o workspace do Render é Hobby, com **2 domínios próprios** já usados pelo LotoManager. O Tankei precisa de 5 (ADR 0044).

## Render: planos (2026)

O Render cobra o **plano do workspace** e, por cima, a **computação** de cada serviço.

| Plano do workspace | Preço/mês | Domínios próprios incluídos |
|---|---|---|
| Hobby | US$ 0 | 2 |
| Pro | US$ 25 (valor fixo, membros ilimitados) | 15 |
| Scale | US$ 499 | 25 |
| Enterprise | sob consulta | — |

- **O domínio a mais custa US$ 0,25 por mês**, conforme a documentação de domínios do Render, em qualquer plano. O certificado HTTPS está incluído.
- **Serviço web:**

| Instância | Configuração | Preço/mês |
|---|---|---|
| Free | 0,1 CPU, 512 MB | grátis, mas dorme |
| Starter | 0,5 CPU, 512 MB | US$ 7 |
| Standard | 1 CPU, 2 GB | US$ 25 |
| Pro | 2 CPU, 4 GB | US$ 85 |

- **Sites estáticos:** grátis, com CDN; contam na banda incluída do workspace (no Hobby, cerca de 5 GB).
- **Render Postgres:** começa em cerca de US$ 6 (256 MB de RAM), com o armazenamento cobrado à parte. Tem PostGIS.
- **Tarefas agendadas (cron):** cobradas por segundo de execução, com mínimo de US$ 1 por mês.
- **Regiões:** Oregon, Ohio, Virgínia, Frankfurt e Singapura. **Não há região no Brasil**: cada requisição do celular leva cerca de 150 ms a mais (ADR 0016).

## Quanto custaria em cada fase (no Render)

| Fase | Composição | US$/mês | R$/mês |
|---|---|---|---|
| **Teste (hoje)**, com os domínios | tudo gratuito + 5 domínios a mais | ~1,25 | ~7 |
| **Homologação** (postos e motoristas testando) | API Starter sem dormir (US$ 7) + Supabase Pro (US$ 25: sem pausa, backup diário, 8 GB) + domínios | ~33 | ~180 |
| **Produção inicial** | workspace Pro (US$ 25) + API Standard (US$ 25) + Supabase Pro com computação maior (~US$ 35) + homologação em paralelo (~US$ 10) | ~95 | ~520 |
| **Produção com escala** (várias cidades) | 2 instâncias da API (US$ 50) + banco maior (~US$ 100) + workspace Pro | ~175+ | ~960+ |

- A produção inicial cabe na estimativa do estudo de viabilidade (R$ 300 a 800).
- O workspace Pro só se justifica com mais pessoas na equipe ou mais de 15 domínios. Até lá, o Hobby com domínios a US$ 0,25 basta.

## Alternativas avaliadas

| Opção | Região no Brasil | Custo estimado (produção inicial) | Prós | Contras |
|---|---|---|---|---|
| **Render + Supabase** (atual) | não (EUA) | ~US$ 60–95 | já funciona; deploy por push; sem servidor para manter | ~150 ms a mais por requisição; dois fornecedores |
| **Fly.io (São Paulo, `gru`) + Supabase (São Paulo)** | sim | ~US$ 40–70 | latência baixa no Brasil; cobrança pelo uso | Postgres gerenciado do Fly é caro (~US$ 38); preço por região com acréscimo; mais configuração (Docker) |
| **Railway** | não | ~US$ 30–60 | simples, parecido com o Render | sem região no Brasil: não resolve a latência |
| **AWS (Lightsail ou ECS + RDS em São Paulo)** | sim | ~US$ 60–150 | infraestrutura completa no Brasil | mais complexo; a região de São Paulo é das mais caras da AWS |
| **Servidor próprio (VPS) + Coolify** | depende (Hetzner não tem; Lightsail SP sim) | ~US$ 10–25 | o mais barato | backup, segurança e atualização do banco ficam com o autor: risco alto para uma pessoa só |
| **Sites estáticos no Cloudflare Pages** | CDN global (com pontos no Brasil) | grátis, domínios ilimitados | resolve o limite de domínios dos sites | mais um fornecedor; o rewrite de `/p/*` vira um redirecionamento ou Worker |

Bancos com região em São Paulo e PostGIS: **Supabase** e **Neon** (este cobra pelo uso, com o Postgres desligando quando parado).

## Portabilidade

A arquitetura não prende o Tankei ao Render:
- a API é Node comum;
- o banco é PostgreSQL padrão, com migrations do Drizzle;
- as imagens usam a interface S3;
- os sites são arquivos estáticos.

Trocar de provedor é configuração e deploy, sem mudar código. Por isso, não é preciso decidir agora.

## Recomendação

1. **Agora (teste):** continuar no Render, **comprando os 3 domínios que faltam** a US$ 0,25 cada, se o painel permitir no Hobby (exige cartão cadastrado). Se não permitir, o plano B é usar só `tankei.com.br` e `teste.tankei.com.br` e manter API, portal e admin no `onrender.com`.
2. **Homologação:** API Starter (sem dormir, para as rotinas da ANP e do IQP) e Supabase Pro. Cerca de **R$ 180 por mês**. Banco novo, já na mesma região da API (ADR 0036).
3. **Antes da produção:** medir no piloto o tempo de resposta do app em Curitibanos. Se os ~150 ms a mais pesarem, migrar a API para o **Fly.io em São Paulo** e o banco para o **Supabase em São Paulo**, com os sites no Cloudflare Pages. Se não pesarem, continuar no Render com o Supabase Pro.
4. **Regra:** API e banco sempre na mesma região. Banco no Brasil com API nos EUA é pior que tudo nos EUA, porque cada consulta atravessa o continente.

## Fontes

- Render: [domínios próprios](https://render.com/docs/custom-domains), [planos de computação](https://render.com/docs/compute-plans), [regiões](https://render.com/docs/regions), [tarefas agendadas](https://render.com/docs/cronjobs), [Postgres](https://render.com/docs/postgresql).
- Comparativos de preços de 2026: [computesphere](https://computesphere.com/compare/render-pricing), [justinmckelvey.com](https://justinmckelvey.com/blog/render-pricing), [whichdevtool](https://whichdevtool.com/tools/render/), [ExpressTech: Render × Railway × Fly.io](https://expresstech.io/render-vs-railway-vs-fly-io-2026-pricing-showdown/), [zenifra: alternativas brasileiras](https://www.zenifra.com/blog/alternativa-brasileira-railway-heroku-vercel), [webtoolkit: hospedagem](https://www.webtoolkit.tech/guides/best-hosting-for-side-projects-2026).
- Neon em São Paulo: [changelog de 2025-02-28](https://neon.com/docs/changelog/2025-02-28).
