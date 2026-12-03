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
    at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:563:21)
    at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
    at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
    at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
    at Object.handler (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:338:14) {
  code: 'MER_ERR_GQL_VALIDATION',
  statusCode: 400,
  errors: [
    GraphQLError: Cannot query field "isTravelling" on type "OtherEventModel".
        at Object.Field (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/validation/rules/FieldsOnCorrectTypeRule.js:80:13)
        at Object.enter (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/language/visitor.js:342:32)
        at Object.enter (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/utilities/TypeInfo.js:834:27)
        at visit (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/language/visitor.js:219:21)
        at validate (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/validation/validate.js:160:24)
        at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:557:32)
        at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
        at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
        at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
        at Object.handler (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:338:14) {
      path: undefined,
      locations: [Array],
      extensions: [Object: null prototype] {}
    },
    GraphQLError: Cannot query field "isTravelling" on type "HourlyAbsenceEventModel".
        at Object.Field (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/validation/rules/FieldsOnCorrectTypeRule.js:80:13)
        at Object.enter (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/language/visitor.js:342:32)
        at Object.enter (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/utilities/TypeInfo.js:834:27)
        at visit (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/language/visitor.js:219:21)
        at validate (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/validation/validate.js:160:24)
        at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:557:32)
        at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
        at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
        at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
        at Object.handler (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:338:14) {
      path: undefined,
      locations: [Array],
      extensions: [Object: null prototype] {}
    },
    GraphQLError: Cannot query field "isTravelling" on type "DailyAbsenceEventModel".
        at Object.Field (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/validation/rules/FieldsOnCorrectTypeRule.js:80:13)
        at Object.enter (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/language/visitor.js:342:32)
        at Object.enter (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/utilities/TypeInfo.js:834:27)
        at visit (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/language/visitor.js:219:21)
        at validate (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/graphql/validation/validate.js:160:24)
        at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:557:32)
        at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
        at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
        at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
        at Object.handler (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:338:14) {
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
    at Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:563:21)
    at _Reply.graphql (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:302:16)
    at executeQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:240:18)
    at executeRegularQuery (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:253:12)
    at Object.handler (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/lib/routes.js:338:14) {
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
