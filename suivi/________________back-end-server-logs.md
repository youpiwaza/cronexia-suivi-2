═══════════════════════════════════════════════════════
🔴 MERCURIUS ERROR DEBUG
═══════════════════════════════════════════════════════
Error message: Bad Request Exception
Error path: [ 'updateCycle' ]
Error locations: [
  {
    "line": 3,
    "column": 5
  }
]
Error extensions: {}
───────────────────────────────────────────────────────
Original Error name: BadRequestException
Original Error message: Bad Request Exception
Original Error: BadRequestException: Bad Request Exception
    at assertCycleNotAssigned (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:249:9)
    at async assertCycleUpdateAllowed (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:271:3)
    at async CyclesService.update (/home/youpiwaza/code/cronexia-gta-back/app/src/cycles/cycles.service.ts:117:5) {
  response: {
    errorCronexia: {
      cronexiaCode: 'CRO_SCH_MOD_000000003',
      criticity: 'error',
      'fr-FR': [Object],
      'en-US': [Object],
      messageTech: 'assertCycleNotAssigned > Cycle assigned to at least one resource'
    }
  },
  status: 400,
  options: {}
}
───────────────────────────────────────────────────────
All execution errors:
  [0] Bad Request Exception
      at line 3, column 5
═══════════════════════════════════════════════════════
More details
---
BadRequestException: Bad Request Exception
    at assertCycleNotAssigned (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:249:9)
    at async assertCycleUpdateAllowed (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/time-management/assert-not-assigned.ts:271:3)
    at async CyclesService.update (/home/youpiwaza/code/cronexia-gta-back/app/src/cycles/cycles.service.ts:117:5) {
  path: [ 'updateCycle' ],
  locations: [ { line: 3, column: 5 } ],
  extensions: [Object: null prototype] {}
}
---
---
---
