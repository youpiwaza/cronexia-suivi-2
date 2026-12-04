═══════════════════════════════════════════════════════
🔴 MERCURIUS ERROR DEBUG
═══════════════════════════════════════════════════════
Error message: calc_theoricalClockingsNumber is set to 0 but theoretical clockings are provided. Remove clockings or set calc_theoricalClockingsNumber to the correct value.
Error path: [ 'updateSchedule' ]
Error locations: [
  {
    "line": 3,
    "column": 5
  }
]
Error extensions: {}
───────────────────────────────────────────────────────
Original Error name: Error
Original Error message: calc_theoricalClockingsNumber is set to 0 but theoretical clockings are provided. Remove clockings or set calc_theoricalClockingsNumber to the correct value.
Original Error: Error: calc_theoricalClockingsNumber is set to 0 but theoretical clockings are provided. Remove clockings or set calc_theoricalClockingsNumber to the correct value.
    at validateScheduleInput (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/service/validate-schedule-input.ts:76:17)
    at SchedulesService.update (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/schedules.service.ts:201:26)
───────────────────────────────────────────────────────
All execution errors:
  [0] calc_theoricalClockingsNumber is set to 0 but theoretical clockings are provided. Remove clockings or set calc_theoricalClockingsNumber to the correct value.
      at line 3, column 5
═══════════════════════════════════════════════════════
More details
---
Error: calc_theoricalClockingsNumber is set to 0 but theoretical clockings are provided. Remove clockings or set calc_theoricalClockingsNumber to the correct value.
    at validateScheduleInput (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/functions/service/validate-schedule-input.ts:76:17)
    at SchedulesService.update (/home/youpiwaza/code/cronexia-gta-back/app/src/schedules/schedules.service.ts:201:26) {
  path: [ 'updateSchedule' ],
  locations: [ { line: 3, column: 5 } ],
  extensions: [Object: null prototype] {}
}
---
---
---
!originalError instanceof HttpException

---

[
  {
    message: 'calc_theoricalClockingsNumber is set to 0 but theoretical clockings are provided. Remove clockings or set calc_theoricalClockingsNumber to the correct value.',
    locations: [ [Object] ],
    path: [ 'updateSchedule' ]
  }
]
