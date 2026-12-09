═══════════════════════════════════════════════════════
🔴 MERCURIUS ERROR DEBUG
═══════════════════════════════════════════════════════
Error message: Cannot read properties of undefined (reading 'value')
Error path: [ 'absenceRightGenerate' ]
Error locations: [
  {
    "line": 3,
    "column": 5
  }
]
Error extensions: {}
───────────────────────────────────────────────────────
Original Error name: TypeError
Original Error message: Cannot read properties of undefined (reading 'value')
Original Error: TypeError: Cannot read properties of undefined (reading 'value')
    at valueFromType (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/value-from-type.ts:39:53)
    at <anonymous> (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/extract-values-from-typed-array.ts:12:38)
    at Array.forEach (<anonymous>)
    at extractValuesFromTypedArray (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/extract-values-from-typed-array.ts:11:28)
    at createCriteriaQuery (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/create-criteria-query.ts:21:53)
    at createResourceQueryFromPopulation (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/create-resource-query-from-population.ts:65:37)
    at craftResourceWhereInputFromPopulations (/home/youpiwaza/code/cronexia-gta-back/app/src/_utility/resource/craft-resource-where-input-from-populations.ts:21:52)
    at gatherResourcesFromTargetPopAndDedup (/home/youpiwaza/code/cronexia-gta-back/app/src/absence-rights/functions/generate/02-gather-resources-from-target-pop-and-dedup.ts:22:68)
    at absenceRightGenerate (/home/youpiwaza/code/cronexia-gta-back/app/src/absence-rights/functions/generate/00-absence-right-generate.ts:47:76)
    at async AbsenceRightsResolver.absenceRightGenerate (/home/youpiwaza/code/cronexia-gta-back/app/src/absence-rights/absence-rights.resolver.ts:1426:20)
───────────────────────────────────────────────────────
All execution errors:
  [0] Cannot read properties of undefined (reading 'value')
      at line 3, column 5
═══════════════════════════════════════════════════════
More details
---
TypeError: Cannot read properties of undefined (reading 'value')
    at valueFromType (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/value-from-type.ts:39:53)
    at <anonymous> (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/extract-values-from-typed-array.ts:12:38)
    at Array.forEach (<anonymous>)
    at extractValuesFromTypedArray (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/extract-values-from-typed-array.ts:11:28)
    at createCriteriaQuery (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/create-criteria-query.ts:21:53)
    at createResourceQueryFromPopulation (/home/youpiwaza/code/cronexia-gta-back/app/src/resources/functions/populations/create-resource-query-from-population.ts:65:37)
    at craftResourceWhereInputFromPopulations (/home/youpiwaza/code/cronexia-gta-back/app/src/_utility/resource/craft-resource-where-input-from-populations.ts:21:52)
    at gatherResourcesFromTargetPopAndDedup (/home/youpiwaza/code/cronexia-gta-back/app/src/absence-rights/functions/generate/02-gather-resources-from-target-pop-and-dedup.ts:22:68)
    at absenceRightGenerate (/home/youpiwaza/code/cronexia-gta-back/app/src/absence-rights/functions/generate/00-absence-right-generate.ts:47:76)
    at async AbsenceRightsResolver.absenceRightGenerate (/home/youpiwaza/code/cronexia-gta-back/app/src/absence-rights/absence-rights.resolver.ts:1426:20) {
  path: [ 'absenceRightGenerate' ],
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
    message: "Cannot read properties of undefined (reading 'value')",
    locations: [ [Object] ],
    path: [ 'absenceRightGenerate' ]
  }
]

---
