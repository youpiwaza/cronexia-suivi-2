═══════════════════════════════════════════════════════
🔴 MERCURIUS ERROR DEBUG
═══════════════════════════════════════════════════════
Error message: Graphql validation error
Error path: undefined
Error locations: undefined
Error extensions: {}
───────────────────────────────────────────────────────
Original Error name: FastifyError
Original Error message: Graphql validation error
Original Error: FastifyError [Error]: Graphql validation error
    at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:611:21)
    at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
    at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
    at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
    at Object.<anonymous> (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:415:14)
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5) {
  code: 'MER_ERR_GQL_VALIDATION',
  statusCode: 400,
  errors: [
    GraphQLError: Field "connect" of required type "FindUniquePeriodInput!" was not provided.
        at coerceInputValueImpl (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/utilities/coerceInputValue.js:158:13)
        at coerceInputValueImpl (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/utilities/coerceInputValue.js:167:34)
        at coerceInputValueImpl (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/utilities/coerceInputValue.js:96:14)
        at coerceInputValue (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/utilities/coerceInputValue.js:79:10)
        at coerceVariableValues (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/execution/values.js:200:69)
        at getVariableValues (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/execution/values.js:113:21)
        at buildExecutionContext (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/execution/execute.js:506:63)
        at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:602:32)
        at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
        at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
        at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
        at Object.<anonymous> (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:415:14)
        at process.processTicksAndRejections (node:internal/process/task_queues:104:5) {
      message: 'Variable "$data" got invalid value { create: { value: 1, unit: "days" } } at "data.reportDelay"; Field "connect" of required type "FindUniquePeriodInput!" was not provided.',
      path: undefined,
      locations: [Array],
      extensions: [Object: null prototype] {}
    }
  ]
}
───────────────────────────────────────────────────────
All execution errors:
  [0] Graphql validation error
═══════════════════════════════════════════════════════
More details
---
FastifyError: Graphql validation error
    at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:611:21)
    at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
    at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
    at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
    at Object.<anonymous> (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:415:14)
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5) {
  path: undefined,
  locations: undefined,
  extensions: [Object: null prototype] {}
}
---
---
---
!originalError instanceof HttpException

---

[
  {
    message: 'Graphql validation error',
    locations: undefined,
    path: undefined
  }
]

---
