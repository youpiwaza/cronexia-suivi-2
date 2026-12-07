
❌ 👨‍💻🌱 Dev Seed process failed: PrismaClientKnownRequestError:
Invalid `prisma.workflowLevel.update()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/prisma/seeds-new/50-dev/workflow/workflow-level-automatic-rules.dev.seed.ts:57:32

  54   idWorkflowLevel,
  55   ...rule
  56 } of DEV_WORKFLOW_LEVEL_AUTOMATIC_RULES) {
→ 57   await prisma.workflowLevel.update(
An operation failed because it depends on one or more records that were required but not found. No record was found for an update.
    at ei.handleRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:7268)
    at ei.handleAndLogRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6593)
    at ei.request (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6300)
    at async a (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:134:9551)
    at async seedDevWorkflowLevelAutomaticRules (/home/youpiwaza/code/cronexia-gta-back/app/prisma/seeds-new/50-dev/workflow/workflow-level-automatic-rules.dev.seed.ts:57:5)
    at async runDevOnlySeeds (/home/youpiwaza/code/cronexia-gta-back/app/prisma/seeds-new/50-dev/_dev-only.orchestrator.ts:47:3)
    at async main (/home/youpiwaza/code/cronexia-gta-back/app/prisma/seed-dev.ts:63:17) {
  code: 'P2025',
  meta: {
    modelName: 'WorkflowLevel',
    cause: 'No record was found for an update.'
  },
  clientVersion: '6.19.3'
}
❌ Fatal error during dev seeding: PrismaClientKnownRequestError:
Invalid `prisma.workflowLevel.update()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/prisma/seeds-new/50-dev/workflow/workflow-level-automatic-rules.dev.seed.ts:57:32

  54   idWorkflowLevel,
  55   ...rule
  56 } of DEV_WORKFLOW_LEVEL_AUTOMATIC_RULES) {
→ 57   await prisma.workflowLevel.update(
An operation failed because it depends on one or more records that were required but not found. No record was found for an update.
    at ei.handleRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:7268)
    at ei.handleAndLogRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6593)
    at ei.request (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6300)
    at async a (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:134:9551)
    at async seedDevWorkflowLevelAutomaticRules (/home/youpiwaza/code/cronexia-gta-back/app/prisma/seeds-new/50-dev/workflow/workflow-level-automatic-rules.dev.seed.ts:57:5)
    at async runDevOnlySeeds (/home/youpiwaza/code/cronexia-gta-back/app/prisma/seeds-new/50-dev/_dev-only.orchestrator.ts:47:3)
    at async main (/home/youpiwaza/code/cronexia-gta-back/app/prisma/seed-dev.ts:63:17) {
  code: 'P2025',
  meta: {
    modelName: 'WorkflowLevel',
    cause: 'No record was found for an update.'
  },
  clientVersion: '6.19.3'
}
error: script "reset-bdd-seed-dev" exited with code 1
error: script "reset-bdd" exited with code 1
