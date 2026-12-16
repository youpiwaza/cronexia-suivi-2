---
PrismaClientExceptionFilter
---
PrismaClientKnownRequestError:
Invalid `this.prisma.arExercise.create()` invocation in
/home/youpiwaza/code/cronexia-gta-back/app/src/ar-exercises/ar-exercises.service.ts:43:35

  40
  41 // * create
  42 async create(data: PrismaClient.ArExerciseCreateInput): Promise<ArExercise> {
→ 43   return this.prisma.arExercise.create(
Unique constraint failed on the fields: (`arVersionId`,`exerciseYear`)
    at ei.handleRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:7268)
    at ei.handleAndLogRequestError (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6593)
    at ei.request (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:125:6300)
    at async a (/home/youpiwaza/code/cronexia-gta-back/app/prisma/generated/client/runtime/library.js:134:9551) {
  code: 'P2002',
  meta: {
    modelName: 'ArExercise',
    target: [ 'arVersionId', 'exerciseYear' ]
  },
  clientVersion: '6.19.3'
}
---
---
---
ArExercise > (arVersionId, exerciseYear): la valeur renseignée est déjà utilisée et doit être unique.
═══════════════════════════════════════════════════════
🔴 MERCURIUS ERROR DEBUG
═══════════════════════════════════════════════════════
Error message: Conflict
Error path: [ 'createArExercise' ]
Error locations: [
  {
    "line": 3,
    "column": 5
  }
]
Error extensions: {}
───────────────────────────────────────────────────────
Original Error name: ConflictException
Original Error message: Conflict
Original Error: ConflictException: Conflict
    at PrismaClientExceptionFilter.catch (/home/youpiwaza/code/cronexia-gta-back/app/src/_utility/filters/exception/prisma-exception.filter.ts:268:15)
    at ExternalExceptionsHandler.invokeCustomFilters (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/exceptions/external-exceptions-handler.js:31:32)
    at ExternalExceptionsHandler.next (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/exceptions/external-exceptions-handler.js:14:29)
    at Object.createArExercise (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/helpers/external-proxy.js:14:42)
    at async Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:650:23) {
  response: {
    statusCode: 409,
    message: 'Conflict',
    details: {
      description: 'La valeur renseignée est déjà utilisée et doit être unique.',
      prisma: [Object]
    },
    errorCronexia: null
  },
  status: 409,
  options: {}
}
───────────────────────────────────────────────────────
All execution errors:
  [0] Conflict
      at line 3, column 5
═══════════════════════════════════════════════════════
More details
---
ConflictException: Conflict
    at PrismaClientExceptionFilter.catch (/home/youpiwaza/code/cronexia-gta-back/app/src/_utility/filters/exception/prisma-exception.filter.ts:268:15)
    at ExternalExceptionsHandler.invokeCustomFilters (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/exceptions/external-exceptions-handler.js:31:32)
    at ExternalExceptionsHandler.next (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/exceptions/external-exceptions-handler.js:14:29)
    at Object.createArExercise (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/@nestjs/core/helpers/external-proxy.js:14:42)
    at async Object.fastifyGraphQl [as graphql] (/home/youpiwaza/code/cronexia-gta-back/app/node_modules/mercurius/index.js:650:23) {
  path: [ 'createArExercise' ],
  locations: [ { line: 3, column: 5 } ],
  extensions: [Object: null prototype] {}
}
---
---
---
