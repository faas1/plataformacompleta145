# ExecutiveAI Pro - Replit Project Documentation

## Overview

ExecutiveAI Pro is a full-stack SaaS platform for business management, offering AI-powered features. It includes an executive dashboard, Google Calendar integration, a Notion-style workspace, billing integration, and biometric authentication. The platform is designed to be production-ready and optimized for Replit deployment, aiming to provide a comprehensive business management solution.

## User Preferences

- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations
- Do not make changes to the folder Z
- Do not make changes to the file Y

## System Architecture

The application is built with a modern tech stack. The frontend uses React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter, with PWA support. The backend is an Express.js and TypeScript API, utilizing PostgreSQL with Drizzle ORM, JWT authentication, multi-tenancy, background job queues, and robust security middleware. The system supports a unified notification service capable of multi-channel delivery (Push, Email, WhatsApp) with intelligent channel selection and user preference integration. UI/UX emphasizes a premium theme with glassmorphism and golden accents, and a newly implemented customizable color scheme selector. The project structure separates frontend, backend, and shared code, ensuring modularity and maintainability.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization.
- Notion-style Workspace with pages and databases.
- Billing with Pluggy.ai integration.
- JWT and optional biometric authentication.
- PWA with offline capabilities and Web Push notifications.

**Technical Implementations:**
- Background job queues for async processing (emails, analytics, notifications, data-processing).
- Rate limiting on API endpoints.
- Multi-tenant architecture.
- Automatic monitoring and limit tracking.
- Redis caching (with in-memory fallback).
- Unified multi-channel notification system.
- Standardized desktop page headers for visual consistency.
- Customizable color scheme selector for user personalization.

## External Dependencies

- **Pluggy.ai:** Open Banking integration (200+ Brazilian banks).
- **Supabase:** Workspace storage.
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration for notifications.
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring.
- **Resend:** Email service.
- **PostgreSQL:** Primary database.

## Estrutura de Páginas e Rotas

### IMPORTANTE: Preservação do Dashboard Executivo

**Páginas Principais:**
1. **/dashboard** - Dashboard Executivo Original (PRESERVAR)
   - Localização: `src/pages/Dashboard.tsx`
   - Métricas de negócio, automação, conexões
   - Visualizações desktop/mobile
   - **NÃO MODIFICAR** esta página ao integrar novas plataformas

2. **/formulario** - Página para Nova Plataforma (INTEGRAÇÃO)
   - Desktop: `src/platforms/desktop/pages/FormularioPage.tsx`
   - Mobile: `src/platforms/mobile/pages/FormularioPage.tsx`
   - Placeholder pronto para receber nova plataforma
   - **USE ESTA PÁGINA** para adicionar nova plataforma

3. **/faturamento** - Sistema de Faturamento Pluggy.ai
   - Layout: `src/components/billing/BillingLayout.tsx`
   - Dashboard: `src/pages/billing/Dashboard.tsx`
   - Já está integrado e funcionando

### Navegação

**Desktop (HeaderNavigation.tsx):**
- Dashboard, Formulário, Análise, Clientes, Calendário, Workspace, Faturamento, Configurações

**Mobile (BottomNav.tsx):**
- Dashboard, Formulário, Faturamento, Clientes, Workspace (5 itens principais)

### Instruções para Integração de Nova Plataforma

**Ao enviar uma nova plataforma para este projeto:**

1. **NUNCA modificar** `src/pages/Dashboard.tsx` - é o dashboard executivo original
2. **USAR** a página `/formulario` para adicionar conteúdo:
   - Substituir conteúdo de `src/platforms/desktop/pages/FormularioPage.tsx`
   - Substituir conteúdo de `src/platforms/mobile/pages/FormularioPage.tsx`
3. **PRESERVAR** todas as rotas existentes em:
   - `src/platforms/desktop/DesktopApp.tsx`
   - `src/platforms/mobile/MobileApp.tsx`
4. **NÃO remover** itens de navegação existentes

### Backup e Recuperação

**Arquivos Críticos a Preservar:**
- `src/pages/Dashboard.tsx` - Dashboard executivo original
- `src/components/HeaderNavigation.tsx` - Menu desktop
- `src/components/BottomNav.tsx` - Menu mobile
- `src/platforms/desktop/DesktopApp.tsx` - Rotas desktop
- `src/platforms/mobile/MobileApp.tsx` - Rotas mobile
- `replit.md` - Esta documentação

**Para exportar/importar sem perder dados:**
1. Sempre manter este arquivo `replit.md` atualizado
2. Fazer commit das mudanças antes de exportar
3. Ao re-importar, verificar se todas as rotas estão presentes
4. Conferir se o Dashboard original está em `/dashboard`
5. Conferir se Formulário está disponível em `/formulario`

## Recent Changes

### October 26, 2025 - Estrutura de Preservação Criada
- ✅ Criada página `/formulario` separada do dashboard executivo
- ✅ Dashboard executivo preservado em `/dashboard`
- ✅ Ambas as páginas adicionadas ao menu (desktop e mobile)
- ✅ Rotas configuradas em DesktopApp e MobileApp
- ✅ Feature module compartilhada criada (para referência futura)
- ✅ Documentação completa de preservação adicionada
- ✅ Página `/faturamento` já existente mantida intacta
- **Estrutura pronta para receber nova plataforma em /formulario**

### October 24, 2025 - Fresh GitHub Import Setup Complete
- Successfully imported GitHub project to Replit from optimized export
- Restored project structure using restore-after-import.sh script
- Created .gitignore file for proper version control (excludes node_modules, dist, env files)
- Installed all npm dependencies (843 packages)
- Configured PostgreSQL database (DATABASE_URL already provisioned)
- Pushed database schema using Drizzle ORM (npm run db:push)
- Configured development workflow (Dev Server) on port 5000
- Verified frontend displays correctly (login page with NEXUS Intelligence branding)
- Set up deployment configuration for production (VM mode with npm build & start)
- Application running successfully with:
  - Frontend: React + Vite on port 5000 with HMR and allowedHosts enabled
  - Backend: Express.js integrated with Vite dev server (localhost backend, 0.0.0.0 frontend)
  - Database: PostgreSQL connected and schema initialized
  - Login credentials: daviemericko@gmail.com / 123456
  - Background job queues: emails, analytics, notifications, data-processing
  - Limit monitoring active (Redis, Supabase bandwidth tracking)
  - PWA support with Service Worker registered
  - Biometric authentication ready (WebAuthn support detected)
- Optional integrations configured to gracefully degrade when not set:
  - Supabase: Using localStorage fallback for workspace
  - Redis: Using in-memory cache
  - Sentry: Monitoring disabled
  - Resend: Email service disabled
  - VAPID keys: Auto-generated for development

**Project Status:** ✅ Production Ready
- All core functionality working
- Database schema deployed
- Development and production environments configured
- Vite config properly set with allowedHosts: true for Replit iframe proxy
- All routes functional and tested
- Premium dark theme with glassmorphism displaying correctly