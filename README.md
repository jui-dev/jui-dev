## Hi, I'm Fatima Jahan Jui 👋

**Software Engineer · Dhaka, Bangladesh**

I build business systems where the numbers have to be right: payroll, accounting, inventory and workforce scheduling. I work across the stack with **Laravel / Vue** and **JavaScript / TypeScript: React, Next.js, Node.js, Express and NestJS**.

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,vue,tailwind,laravel,php,nodejs,nestjs,express,postgres,mysql,sqlite,mongodb,prisma,docker,vitest,git&perline=10" alt="TypeScript, JavaScript, React, Next.js, Vue, Tailwind CSS, Laravel, PHP, Node.js, NestJS, Express, PostgreSQL, MySQL, SQLite, MongoDB, Prisma, Docker, Vitest, Git" />
</p>

### What I care about

- **Correct money and stock.** Double-entry books that always balance, integer money, history that is reversed rather than rewritten.
- **Access control that can't be skipped.** Permissions checked on every route, and tenant or outlet boundaries enforced by the database itself.
- **Tests that prove it.** Unit, integration and end-to-end tests against real databases, run in CI.

### Featured projects

#### 🛡️ [SentinelOps](https://github.com/jui-dev/SentinelOps)
Multi-tenant incident management: teams declare, investigate and resolve incidents against the services they own.
- Tenant isolation in three layers. Composite foreign keys make cross-organization links impossible in the database.
- Refresh tokens stored as hashes and rotated on every use, with reuse detection that revokes the whole token family.
- About 4,400 automated tests, including integration tests against real PostgreSQL, all run in CI.

`NestJS` `Next.js` `TypeScript` `PostgreSQL` `Prisma` `Docker`

#### 📦 [Supply to Sale](https://github.com/jui-dev/Supply-to-Sale-Project)
Retail inventory, sales and accounting system: purchasing, transfers, point of sale, online orders and returns.
- Stock and money move in one database transaction. Either both happen or neither does.
- Row locks mean two cashiers can't sell the last unit twice; checkout tokens make retries safe.
- No ledger balance is stored. The whole ledger can be rebuilt from documents and must still reconcile.

`Laravel 12` `PHP 8.2` `MySQL` `PHPUnit`

#### 💰 [FinPilot](https://github.com/jui-dev/FinPilot)
Personal finance app that shows how much money is actually free after card debt, upcoming commitments and reserved funds.
- A derived ledger: transactions are the only truth, so balances can never drift.
- Money is never a float. Integer minor units are enforced by a database `CHECK`.
- Architecture rules enforced by lint and tests: the domain layer stays pure and deterministic.

`Next.js` `React` `TypeScript` `SQLite` `Drizzle` `Vitest` `Playwright`

### Experience

**Software Engineer, Mellowhost Ltd.** · May 2025 – May 2026
Built the payroll module of an enterprise ERP (Laravel 11, Vue 3, Inertia.js, TypeScript), a workforce scheduling and attendance platform (React, Node.js, Express) and financial reporting for the accounting module. *This work lives in private company repositories.*

### Get in touch

[LinkedIn](https://linkedin.com/in/fatima-jahan-jui) · Open to Software Engineer roles
