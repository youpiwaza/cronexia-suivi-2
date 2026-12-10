# Bug: Impossible de supprimer un cycle non affecté

Erreur reçue par l'utilisateur dans le front (popin notification)

```bash
Invalid `prisma.cycle.findUniqueOrThrow()` invocation in /home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:48 132 ): Promise<{ code: string; count: number } | null> { 133 if (!cycle) return null; 134 → 135 const { idCycle, code } = await prisma.cycle.findUniqueOrThrow( An operation failed because it depends on one or more records that were required but not found. No record was found for a query.
```

Erreur dans le backend

```bash
═══════════════════════════════════════════════════════
🔴 MERCURIUS ERROR DEBUG
═══════════════════════════════════════════════════════
Error message:
Invalid `prisma.cycle.findUniqueOrThrow()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:48

  132 ): Promise<{ code: string; count: number } | null> {
  133   if (!cycle) return null;
  134
→ 135   const { idCycle, code } = await prisma.cycle.findUniqueOrThrow(
An operation failed because it depends on one or more records that were required but not found. No record was found for a query.
Error path: [ 'deleteCycle', 'frozenMessage' ]
Error locations: [
  {
    "line": 10,
    "column": 7
  }
]
Error extensions: {}
───────────────────────────────────────────────────────
Original Error name: PrismaClientKnownRequestError
Original Error message:
Invalid `prisma.cycle.findUniqueOrThrow()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:48

  132 ): Promise<{ code: string; count: number } | null> {
  133   if (!cycle) return null;
  134
→ 135   const { idCycle, code } = await prisma.cycle.findUniqueOrThrow(
An operation failed because it depends on one or more records that were required but not found. No record was found for a query.
Original Error: PrismaClientKnownRequestError:
Invalid `prisma.cycle.findUniqueOrThrow()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:48

  132 ): Promise<{ code: string; count: number } | null> {
  133   if (!cycle) return null;
  134
→ 135   const { idCycle, code } = await prisma.cycle.findUniqueOrThrow(
An operation failed because it depends on one or more records that were required but not found. No record was found for a query.
    at ei.handleRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:7268)
    at ei.handleAndLogRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6593)
    at ei.request (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6300)
    at async a (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:134:9551)
    at async cycleFreeze (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:29)
    at async cycleFrozenMessage (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:124:18)
    at async Object.target [as frozenMessage] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/helpers/external-context-creator.js:74:28)
    at async Promise.all (index 6)
    at async Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:650:23) {
  code: 'P2025',
  meta: { modelName: 'Cycle', cause: 'No record was found for a query.' },
  clientVersion: '6.19.3'
}
───────────────────────────────────────────────────────
All execution errors:
  [0]
Invalid `prisma.cycle.findUniqueOrThrow()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:48

  132 ): Promise<{ code: string; count: number } | null> {
  133   if (!cycle) return null;
  134
→ 135   const { idCycle, code } = await prisma.cycle.findUniqueOrThrow(
An operation failed because it depends on one or more records that were required but not found. No record was found for a query.
      at line 10, column 7
═══════════════════════════════════════════════════════
More details
---
PrismaClientKnownRequestError:
Invalid `prisma.cycle.findUniqueOrThrow()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:48

  132 ): Promise<{ code: string; count: number } | null> {
  133   if (!cycle) return null;
  134
→ 135   const { idCycle, code } = await prisma.cycle.findUniqueOrThrow(
An operation failed because it depends on one or more records that were required but not found. No record was found for a query.
    at ei.handleRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:7268)
    at ei.handleAndLogRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6593)
    at ei.request (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6300)
    at async a (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:134:9551)
    at async cycleFreeze (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:29)
    at async cycleFrozenMessage (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:124:18)
    at async Object.target [as frozenMessage] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/helpers/external-context-creator.js:74:28)
    at async Promise.all (index 6)
    at async Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:650:23) {
  path: [ 'deleteCycle', 'frozenMessage' ],
  locations: [ { line: 10, column: 7 } ],
  extensions: [Object: null prototype] {}
}
---
---
---
!originalError instanceof HttpException

---

[
  {
    message: '\n' +
      'Invalid `prisma.cycle.findUniqueOrThrow()` invocation in\n' +
      '/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:135:48\n' +
      '\n' +
      '  132 ): Promise<{ code: string; count: number } | null> {\n' +
      '  133   if (!cycle) return null;\n' +
      '  134 \n' +
      '→ 135   const { idCycle, code } = await prisma.cycle.findUniqueOrThrow(\n' +
      'An operation failed because it depends on one or more records that were required but not found. No record was found for a query.',
    locations: [ [Object] ],
    path: [ 'deleteCycle', 'frozenMessage' ]
  }
]

---
```

---

## Correctifs

1. Permettre la suppression
2. Création d'une erreur classique Cronexia, afin de gérer l'async
   1. Dans le cas ou un cycle est créé, la page d'administration reste ouverte (le bouton n'est pas désactivé) & entre temps un autre admin affecte le cycle à une resource ~> erreur lors de la vérificatino backend
   2. cf. `cronexia-gta-back\app\src\_utility\error\cronexia-error-dictionnary.ts`
   3. cf. `cronexia-gta-back\_docs\12-erreurs-gestion-cronexia.md`
