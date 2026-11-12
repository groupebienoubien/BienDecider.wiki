Cette page est calculée depuis le code à chaque fusion sur `main`. Elle dit ce qui existe, pas pourquoi : les explications sont dans les guides.

## Versions

| Composant | Version |
|---|---|
| `next` | 16.4.5 |
| `react` | 19.3.1 |
| `prisma` | 7.10.1 |
| `@anthropic-ai/sdk` | 1.6.0 |
| `@playwright/test` | 1.65.0 |
| `typescript` | 5 |

## Commandes npm

| Commande | Ce qu'elle lance |
|---|---|
| `npm run dev` | `next dev` |
| `npm run build` | `next build` |
| `npm run vercel-build` | `node scripts/migrate-on-deploy.cjs && next build` |
| `npm run start` | `next start` |
| `npm run lint` | `eslint --max-warnings 0` |
| `npm run test:ux` | `playwright test tests/user-journey.spec.ts --workers=1` |
| `npm run test:brand` | `playwright test tests/brand.spec.ts --workers=1` |
| `npm run test:gmail` | `playwright test tests/gmail.spec.ts --workers=1` |
| `npm run test:facebook` | `playwright test tests/facebook.spec.ts --workers=1` |
| `npm run migrate:oauth-tokens` | `node --experimental-strip-types scripts/migrate-oauth-token-encryption.cjs` |
| `npm run test:linkedin` | `playwright test tests/linkedin.spec.ts --workers=1` |
| `npm run test:delegation` | `playwright test tests/delegation.spec.ts --workers=1` |
| `npm run test:engine` | `playwright test tests/engine.spec.ts --workers=1` |
| `npm run test:sources` | `playwright test tests/sources.spec.ts --workers=1` |
| `npm run test:security` | `playwright test tests/security.spec.ts --workers=1` |
| `npm run test:session` | `node --experimental-strip-types --test tests/session-token.test.mjs` |
| `npm run test:brand-kit` | `node --experimental-strip-types --test tests/brand-kit.test.mjs tests/photo-rules.test.mjs` |
| `npm run test:mesures` | `node --experimental-strip-types --test tests/visit-trace.test.mjs tests/activation.test.mjs` |
| `npm run test:mission-form-errors` | `node --experimental-strip-types --test tests/mission-form-errors.test.mjs` |
| `npm run test:findings` | `node --experimental-strip-types --test tests/findings-rules.test.mjs` |
| `npm run test:intelligence` | `node --experimental-strip-types --test tests/onboarding-intelligence-rules.test.mjs` |
| `npm run test:public-sources` | `node --experimental-strip-types --test tests/public-sources.test.mjs` |
| `npm run test:voice` | `node --experimental-strip-types --test tests/voice.test.mjs tests/chat-stream.test.mjs tests/chat-format.test.mjs` |
| `npm run test:database-url` | `node --experimental-strip-types --test tests/database-url.test.mjs` |
| `npm run postinstall` | `prisma generate` |

## Workflows GitHub Actions

| Workflow | Déclencheurs |
|---|---|
| [Backlog Issues](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/backlog.yml) | `push`, `workflow_dispatch` |
| [CI](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/ci.yml) | `pull_request`, `push`, `workflow_dispatch` |
| [CodeQL](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/codeql.yml) | `pull_request`, `push`, `schedule`, `workflow_dispatch` |
| [Delegation policy](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/delegation-policy.yml) | `push`, `workflow_dispatch` |
| [Delegation risk progress](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/delegation-risk-progress.yml) | `push`, `workflow_dispatch` |
| [Publications planifiées](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/publications-cron.yml) | `schedule`, `workflow_dispatch` |
| [Smoke test](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/smoke.yml) | `deployment_status`, `workflow_dispatch` |
| [Wiki](https://github.com/groupebienoubien/BienDecider/blob/main/.github/workflows/wiki.yml) | `push`, `workflow_dispatch` |

## Fichiers à relecture obligatoire

Une PR qui touche l'un de ces chemins exige l'approbation de l'autre fondateur ([CODEOWNERS](https://github.com/groupebienoubien/BienDecider/blob/main/.github/CODEOWNERS)).

| Chemin | Propriétaires |
|---|---|
| `/prisma/` | @RemiJolivalt @samirt-hue |
| `/prisma.config.ts` | @RemiJolivalt @samirt-hue |
| `/scripts/migrate-on-deploy.cjs` | @RemiJolivalt @samirt-hue |
| `/src/lib/prisma.ts` | @RemiJolivalt @samirt-hue |
| `/.github/` | @RemiJolivalt @samirt-hue |
| `/vercel.json` | @RemiJolivalt @samirt-hue |
| `/src/lib/session.ts` | @RemiJolivalt @samirt-hue |
| `/src/lib/password.ts` | @RemiJolivalt @samirt-hue |
| `/src/lib/admin.ts` | @RemiJolivalt @samirt-hue |
| `/src/lib/oauth/` | @RemiJolivalt @samirt-hue |
| `/src/app/api/auth/` | @RemiJolivalt @samirt-hue |
| `/src/app/api/oauth/` | @RemiJolivalt @samirt-hue |
| `/src/lib/delegation-risk.ts` | @RemiJolivalt @samirt-hue |
| `/src/lib/delegation-policy.ts` | @RemiJolivalt @samirt-hue |
| `/src/app/api/admin/` | @RemiJolivalt @samirt-hue |
| `/src/lib/outreach.ts` | @RemiJolivalt @samirt-hue |
| `/src/lib/site/publish.ts` | @RemiJolivalt @samirt-hue |
| `/src/app/api/gmail/` | @RemiJolivalt @samirt-hue |
| `/src/app/api/facebook/` | @RemiJolivalt @samirt-hue |
| `/src/app/api/proposals/` | @RemiJolivalt @samirt-hue |
| `/src/app/api/cron/` | @RemiJolivalt @samirt-hue |

## Pages de l'application

| Adresse | Code |
|---|---|
| `/admin/entreprises/[id]` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/admin/entreprises/[id]/page.tsx) |
| `/admin/mesures` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/admin/mesures/page.tsx) |
| `/admin` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/admin/page.tsx) |
| `/admin/risques` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/admin/risques/page.tsx) |
| `/atelier/[id]` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/atelier/[id]/page.tsx) |
| `/atelier` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/atelier/page.tsx) |
| `/bienvenue/compte` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/bienvenue/compte/page.tsx) |
| `/bienvenue/missions` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/bienvenue/missions/page.tsx) |
| `/bienvenue` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/bienvenue/page.tsx) |
| `/canaux` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/canaux/page.tsx) |
| `/cgu` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/cgu/page.tsx) |
| `/cockpit` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/cockpit/page.tsx) |
| `/compte` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/compte/page.tsx) |
| `/confidentialite` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/confidentialite/page.tsx) |
| `/connexions` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/connexions/page.tsx) |
| `/dashboard` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/dashboard/page.tsx) |
| `/diagnostic` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/diagnostic/page.tsx) |
| `/entreprise` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/entreprise/page.tsx) |
| `/equipe` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/equipe/page.tsx) |
| `/login` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/login/page.tsx) |
| `/mentions-legales` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/mentions-legales/page.tsx) |
| `/missions/[id]` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/missions/[id]/page.tsx) |
| `/missions/nouvelle` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/missions/nouvelle/page.tsx) |
| `/missions` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/missions/page.tsx) |
| `/mot-de-passe-oublie` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/mot-de-passe-oublie/page.tsx) |
| `/onboarding` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/onboarding/page.tsx) |
| `/` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/page.tsx) |
| `/prospection` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/prospection/page.tsx) |
| `/rapport` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/rapport/page.tsx) |
| `/reinitialiser` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/reinitialiser/page.tsx) |
| `/resultats` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/resultats/page.tsx) |
| `/signup` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/signup/page.tsx) |
| `/site/[slug]/[page]` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/site/[slug]/[page]/page.tsx) |
| `/site/[slug]` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/site/[slug]/page.tsx) |
| `/strategie` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/strategie/page.tsx) |
| `/studio/[id]` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/studio/[id]/page.tsx) |
| `/verifier-email` | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/verifier-email/page.tsx) |

## Routes API

Toute nouvelle route doit être déclarée dans `tests/security.spec.ts` quand ce fichier existe, sinon la CI échoue.

| Route | Méthodes | Code |
|---|---|---|
| `/api/action-plan/[id]/launch` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/action-plan/[id]/launch/route.ts) |
| `/api/action-plan/[id]` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/action-plan/[id]/route.ts) |
| `/api/action-plan` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/action-plan/route.ts) |
| `/api/admin/channel-access` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/channel-access/route.ts) |
| `/api/admin/companies/[id]/limits` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/companies/[id]/limits/route.ts) |
| `/api/admin/companies/[id]` | DELETE | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/companies/[id]/route.ts) |
| `/api/admin/companies/[id]/suspension` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/companies/[id]/suspension/route.ts) |
| `/api/admin/delegation-risk` | GET, PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/delegation-risk/route.ts) |
| `/api/admin/feedback/[id]` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/feedback/[id]/route.ts) |
| `/api/admin/llm-credit` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/llm-credit/route.ts) |
| `/api/admin/mesures/export` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/mesures/export/route.ts) |
| `/api/admin/signup-control` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/signup-control/route.ts) |
| `/api/admin/usage-alerts` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/admin/usage-alerts/route.ts) |
| `/api/agencies/search` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/agencies/search/route.ts) |
| `/api/agent-runs/[id]` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/agent-runs/[id]/route.ts) |
| `/api/agent-runs` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/agent-runs/route.ts) |
| `/api/agents/contenu/run` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/agents/contenu/run/route.ts) |
| `/api/agents/demarchage/run` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/agents/demarchage/run/route.ts) |
| `/api/agents/marketing/run` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/agents/marketing/run/route.ts) |
| `/api/audit-findings` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/audit-findings/route.ts) |
| `/api/auth/forgot-password` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/forgot-password/route.ts) |
| `/api/auth/login` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/login/route.ts) |
| `/api/auth/logout` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/logout/route.ts) |
| `/api/auth/password` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/password/route.ts) |
| `/api/auth/resend-verification` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/resend-verification/route.ts) |
| `/api/auth/reset-password` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/reset-password/route.ts) |
| `/api/auth/signup` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/signup/route.ts) |
| `/api/auth/verify-email` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/auth/verify-email/route.ts) |
| `/api/bienvenue/analyse` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/bienvenue/analyse/route.ts) |
| `/api/bienvenue/intelligence` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/bienvenue/intelligence/route.ts) |
| `/api/bienvenue` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/bienvenue/route.ts) |
| `/api/channel-access` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/channel-access/route.ts) |
| `/api/co-ceo/message` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/co-ceo/message/route.ts) |
| `/api/co-ceo/messages` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/co-ceo/messages/route.ts) |
| `/api/co-ceo/missions` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/co-ceo/missions/route.ts) |
| `/api/co-ceo/pending-actions/[id]` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/co-ceo/pending-actions/[id]/route.ts) |
| `/api/co-ceo/plan` | GET, POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/co-ceo/plan/route.ts) |
| `/api/companies/delete` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/companies/delete/route.ts) |
| `/api/companies/direction` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/companies/direction/route.ts) |
| `/api/companies/outreach` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/companies/outreach/route.ts) |
| `/api/companies` | PATCH, GET, POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/companies/route.ts) |
| `/api/contents/[id]/diffusion` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/contents/[id]/diffusion/route.ts) |
| `/api/contents/[id]/photo` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/contents/[id]/photo/route.ts) |
| `/api/contents/[id]` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/contents/[id]/route.ts) |
| `/api/contents/[id]/visuel` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/contents/[id]/visuel/route.ts) |
| `/api/credits` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/credits/route.ts) |
| `/api/cron/drafts` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/cron/drafts/route.ts) |
| `/api/cron/publications` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/cron/publications/route.ts) |
| `/api/cron/weekly-review` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/cron/weekly-review/route.ts) |
| `/api/delegation` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/delegation/route.ts) |
| `/api/entreprise/ambition` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/entreprise/ambition/route.ts) |
| `/api/entreprise/capacite` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/entreprise/capacite/route.ts) |
| `/api/entreprise/concurrents/[id]/statut` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/entreprise/concurrents/[id]/statut/route.ts) |
| `/api/entreprise/constats/[id]/correction` | POST, DELETE | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/entreprise/constats/[id]/correction/route.ts) |
| `/api/entreprise/marque/logo` | POST, DELETE | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/entreprise/marque/logo/route.ts) |
| `/api/entreprise/marque` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/entreprise/marque/route.ts) |
| `/api/facebook-page` | GET, POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/facebook-page/route.ts) |
| `/api/facebook/disconnect` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/facebook/disconnect/route.ts) |
| `/api/facebook/page` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/facebook/page/route.ts) |
| `/api/feedback` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/feedback/route.ts) |
| `/api/gmail/disconnect` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/gmail/disconnect/route.ts) |
| `/api/gmail/send` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/gmail/send/route.ts) |
| `/api/google-place` | GET, POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/google-place/route.ts) |
| `/api/health` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/health/route.ts) |
| `/api/ideas/[id]` | DELETE | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/ideas/[id]/route.ts) |
| `/api/journal/export` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/journal/export/route.ts) |
| `/api/leads/[id]` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/leads/[id]/route.ts) |
| `/api/linkedin/disconnect` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/linkedin/disconnect/route.ts) |
| `/api/missions/[id]/content` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/missions/[id]/content/route.ts) |
| `/api/missions/[id]/decision` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/missions/[id]/decision/route.ts) |
| `/api/missions/[id]/reexamen` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/missions/[id]/reexamen/route.ts) |
| `/api/missions/[id]/report` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/missions/[id]/report/route.ts) |
| `/api/missions/[id]/transition` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/missions/[id]/transition/route.ts) |
| `/api/missions/catalogue` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/missions/catalogue/route.ts) |
| `/api/missions` | GET, POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/missions/route.ts) |
| `/api/oauth/gmail/callback` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/gmail/callback/route.ts) |
| `/api/oauth/gmail/start` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/gmail/start/route.ts) |
| `/api/oauth/google/callback` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/google/callback/route.ts) |
| `/api/oauth/google/start` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/google/start/route.ts) |
| `/api/oauth/linkedin/callback` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/linkedin/callback/route.ts) |
| `/api/oauth/linkedin/start` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/linkedin/start/route.ts) |
| `/api/oauth/meta/callback` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/meta/callback/route.ts) |
| `/api/oauth/meta/start` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/oauth/meta/start/route.ts) |
| `/api/onboarding/interpret` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/onboarding/interpret/route.ts) |
| `/api/proposals/[id]/execute` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/proposals/[id]/execute/route.ts) |
| `/api/proposals/[id]/restore` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/proposals/[id]/restore/route.ts) |
| `/api/proposals/[id]/revise` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/proposals/[id]/revise/route.ts) |
| `/api/proposals/[id]/revisions` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/proposals/[id]/revisions/route.ts) |
| `/api/proposals/[id]` | PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/proposals/[id]/route.ts) |
| `/api/proposals/[id]/versions` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/proposals/[id]/versions/route.ts) |
| `/api/proposals` | GET | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/proposals/route.ts) |
| `/api/site/photos/[id]` | DELETE, PATCH | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/site/photos/[id]/route.ts) |
| `/api/site/photos` | GET, POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/site/photos/route.ts) |
| `/api/site/republish` | POST | [source](https://github.com/groupebienoubien/BienDecider/blob/main/src/app/api/site/republish/route.ts) |

## Modèle de données

Source : [prisma/schema.prisma](https://github.com/groupebienoubien/BienDecider/blob/main/prisma/schema.prisma). Migrations versionnées : `0_init`, `20261012183000_proposal_rejection_reason`, `20261012210000_uncovered_request`, `20261013120000_linkedin_authorization`, `20261014100000_session_version`, `20261014220000_proposal_versions`, `20261015100000_agent_runs`, `20261015200000_lead_followup`, `20261016100000_auth_throttle`, `20261018180000_plan_themes_audit_sources`, `20261020211409_plan_item_outcome`, `20261022120000_agent_run_failure_reason`, `20261023100000_paul_pending_action`, `20261023120000_company_owner_name`, `20261024100000_run_cap_indexes`, `20261024120000_proposal_revision`, `20261024140000_action_plan_item_updated_at`, `20261024160000_chat_message_limits`, `20261024180000_action_plan_launch_extras`, `20261024190000_site_photos`, `20261025120000_google_place_sources`, `20261025150000_facebook_page_link`, `20261026120000_proposal_revision_note`, `20261105120000_signup_control`, `20261105160000_email_verification`, `20261105180000_company_suspension`, `20261105190000_usage_alerts`, `20261105200000_feedback`, `20261105210000_ops_monitoring`, `20261106090000_missions_credits`, `20261106100000_workspace_v52_journal`, `20261106110000_bascule_v52`, `20261106120000_mission_contents`, `20261106130000_publications_delegation`, `20261106140000_paul_contextes`, `20261106150000_publication_cancelled_by`, `20261106160000_channel_access`, `20261107090000_partnership_agencies`, `20261107120000_mission_report_decision`, `20261107130000_idees`, `20261107140000_provenance_missions`, `20261107150000_parcours_entree`, `20261107160000_analyse_brouillon`, `20261107170000_ambition_interpretee`, `20261108100000_mission_agent_risque`, `20261108110000_origines_profil`, `20261109100000_marque_confirmee`, `20261109110000_photo_visuel`, `20261109130000_logo_marque`, `20261109140000_trace_visites`, `20261109150000_correction_constats`, `20261110120000_concurrents_a_confirmer`, `20261112120000_intelligence_brouillon`, `20261112183000_onboarding_public_sources`.

| Table | Champs | Premiers champs |
|---|---|---|
| `Company` | 94 | id, ownerEmail, passwordHash, sessionVersion, dailyAgentRunLimit, monthlyAgentRunLimit, dailyChatMessageLimit, monthlyChatMessageLimit, … |
| `LinkedInAuthorization` | 7 | stateHash, companyId, company, sessionHash, nonce, redirectUri, expiresAt |
| `Lead` | 22 | id, companyId, company, proposalId, proposal, name, reason, publicContact, … |
| `UsageEvent` | 13 | id, companyId, company, agentRunId, agentRun, agent, model, inputTokens, … |
| `UsageReservation` | 9 | id, companyId, company, purpose, amountUsd, createdAt, expiresAt, releasedAt, … |
| `ActionPlanItem` | 17 | id, companyId, company, agent, title, rationale, launchExtras, outcome, … |
| `AgentRun` | 26 | id, companyId, company, planItemId, planItem, agent, requestKey, activeDedupeKey, … |
| `AgentRunAttempt` | 10 | id, companyId, company, agentRunId, agentRun, status, queuedAt, startedAt, … |
| `ChatMessage` | 8 | id, companyId, company, role, content, contextKey, createdAt, pendingActions |
| `PaulPendingAction` | 11 | id, companyId, company, chatMessageId, chatMessage, type, payload, status, … |
| `SitePhoto` | 10 | id, companyId, company, url, pathname, alt, width, height, … |
| `AuditFinding` | 23 | id, companyId, company, category, title, content, whatWorks, toImprove, … |
| `SourceRead` | 12 | id, companyId, company, agentRunId, agentRun, source, target, subject, … |
| `ChannelConnection` | 9 | id, companyId, company, channel, status, accessToken, refreshToken, expiresAt, … |
| `AgentProposal` | 22 | id, companyId, company, agentRunId, agentRun, agent, kind, title, … |
| `ProposalRevision` | 10 | id, proposalId, proposal, fromVersion, previousContent, source, instruction, note, … |
| `ExecutionLog` | 6 | id, proposalId, proposal, executedAt, result, detail |
| `AuthThrottle` | 3 | key, count, windowStart |
| `DelegationRiskSetting` | 6 | id, actionKind, riskLevel, updatedBy, updatedAt, createdAt |
| `SignupControl` | 5 | id, open, dailyCap, updatedBy, updatedAt |
| `SignupDay` | 2 | day, count |
| `EmailToken` | 8 | id, companyId, company, kind, tokenHash, expiresAt, usedAt, createdAt |
| `UncoveredRequest` | 7 | id, companyId, company, request, closestAlternative, source, createdAt |
| `UsageAlertSetting` | 5 | id, companyDailyUsd, totalDailyUsd, updatedBy, updatedAt |
| `UsageAlert` | 7 | id, day, scope, label, thresholdUsd, costUsd, createdAt |
| `Feedback` | 8 | id, companyId, kind, page, text, handledAt, createdAt, company |
| `ErrorEvent` | 8 | id, fingerprint, message, path, method, routeType, digest, createdAt |
| `LlmCreditSetting` | 6 | id, balanceUsd, balanceAt, alertBelowUsd, updatedBy, updatedAt |
| `Mission` | 32 | id, companyId, template, channel, stopRuleDays, title, outcome, originalOutcome, … |
| `Idea` | 6 | id, companyId, text, createdAt, convertedMissionId, company |
| `MissionReport` | 10 | id, missionId, qualifiedLeads, meetings, signedRevenue, note, publicationCount, createdAt, … |
| `MissionDecision` | 8 | id, missionId, choice, publicationCount, reportId, createdAt, mission, report |
| `CreditLedger` | 10 | id, companyId, delta, kind, label, missionId, balanceAfter, createdAt, … |
| `JournalEntry` | 8 | id, companyId, missionId, code, actor, params, createdAt, company |
| `MissionContent` | 17 | id, companyId, missionId, channel, format, currentNumber, validatedNumber, validatedAt, … |
| `ContentVersion` | 14 | id, contentId, number, title, body, author, note, rejectedAt, … |
| `Publication` | 25 | id, companyId, missionId, contentId, versionNumber, title, channel, channelLabel, … |
| `PublicationRecipient` | 12 | id, publicationId, leadId, name, email, status, externalId, failureReason, … |
| `SitePage` | 10 | id, companyId, missionId, slug, title, body, versionNumber, publishedAt, … |
| `ChannelRollout` | 4 | channel, openToAll, updatedBy, updatedAt |
| `ChannelAccess` | 8 | id, companyId, channel, status, requestedAt, grantedAt, grantedBy, company |
| `OnboardingDraft` | 12 | id, tokenHash, step, furthestStep, profile, ambition, profileConfirmed, diagnosticReady, … |
| `VisitTrace` | 12 | id, startedOn, lastStep, abandonedStep, trade, department, hasWebsite, sourcesRead, … |

## Variables d'environnement lues par le code

Seuls les noms figurent ici. Les valeurs vivent dans Vercel et dans le fichier `.env` local, jamais dans le dépôt.

`ADMIN_EMAILS`, `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `APP_BASE_URL`, `BLOB_READ_WRITE_TOKEN`, `CRON_SECRET`, `DATABASE_POOL_MAX`, `DATABASE_POSTGRES_URL`, `DATABASE_PRISMA_DATABASE_URL`, `DATABASE_URL`, `GITHUB_REF_NAME`, `GITHUB_REPOSITORY`, `GITHUB_SHA`, `GMAIL_OAUTH_CLIENT_ID`, `GMAIL_OAUTH_CLIENT_SECRET`, `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET`, `GOOGLE_PLACES_API_KEY`, `GOOGLE_TOKEN_ENCRYPTION_KEY`, `LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET`, `LINKEDIN_TOKEN_ENCRYPTION_KEY`, `META_APP_ID`, `META_APP_SECRET`, `META_LOGIN_CONFIG_ID`, `META_TOKEN_ENCRYPTION_KEY`, `MIGRATE_ON_DEPLOY`, `NEXT_RUNTIME`, `NODE_ENV`, `OAUTH_TOKEN_ENCRYPTION_KEY`, `OUTREACH_EMAIL_PROVIDER_API_KEY`, `SERVICE_MAIL_FROM`, `SERVICE_SMTP_URL`, `SESSION_SECRET`, `VERCEL_ENV`, `VERCEL_GIT_COMMIT_SHA`

## Tests

[brand.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/brand.spec.ts), [delegation.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/delegation.spec.ts), [engine-run-boundaries.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/engine-run-boundaries.spec.ts), [engine.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/engine.spec.ts), [facebook.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/facebook.spec.ts), [gmail.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/gmail.spec.ts), [linkedin.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/linkedin.spec.ts), [mission-planning.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/mission-planning.spec.ts), [onboarding-quality.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/onboarding-quality.spec.ts), [security.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/security.spec.ts), [sources.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/sources.spec.ts), [user-journey.spec.ts](https://github.com/groupebienoubien/BienDecider/blob/main/tests/user-journey.spec.ts)
