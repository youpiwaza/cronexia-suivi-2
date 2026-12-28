Summary of all failing tests
FAIL user-profile-instances/functions/workflow-resource/user-profile-instance-update-wrls-status-with-cascade.spec.ts
  ● userProfileInstanceUpdateWrlsStatusWithCascade — demande d’annulation › valide sans contrôle de pièces jointes ni de délai différé

    syncManualTakesForWorkflowResource requires PopulationsService and ResourcesService

      42 |
      209 |         prisma: tx,
    > 210 |         populationsService: eventRightsGuardDeps.populationsService,
          |                             ^
      211 |         resourcesService: eventRightsGuardDeps.resourcesService,
      212 |         idWorkflowResource,
      213 |       });

      at resources/functions/workflow-resource/resources-submit-workflow-resource.ts:210:29
      at resourcesSubmitWorkflowResource (resources/functions/workflow-resource/resources-submit-workflow-resource.ts:168:21)
      at submit (resources/functions/workflow-resource/resources-submit-workflow-resource.spec.ts:407:5)
      at Object.<anonymous> (resources/functions/workflow-resource/resources-submit-workflow-resource.spec.ts:421:24)

  ● resourcesSubmitWorkflowResource — GTA-1911 génération › solde de droit insuffisant → la soumission validée est rejetée

    expect(received).rejects.toBeInstanceOf(expected)

    Expected constructor: BadRequestException
    Received constructor: ReferenceError

      556 |         enqueue,
      557 |       ),
    > 558 |     ).rejects.toBeInstanceOf(BadRequestException);
          |               ^
      559 |
      560 |     expect(enqueue).not.toHaveBeenCalled();
      561 |   });

      at Object.toBeInstanceOf (../node_modules/expect/build/index.js:218:22)
      at Object.<anonymous> (resources/functions/workflow-resource/resources-submit-workflow-resource.spec.ts:558:15)

  ● resourcesSubmitWorkflowResource — GTA-1911 génération › eventByDay sans valideur passe les dates de ligne a la generation

    ReferenceError: eventRightsGuardDeps is not defined

      208 |       await syncManualTakesForWorkflowResource({
      209 |         prisma: tx,
    > 210 |         populationsService: eventRightsGuardDeps.populationsService,
          |                             ^
      211 |         resourcesService: eventRightsGuardDeps.resourcesService,
      212 |         idWorkflowResource,
      213 |       });

      at resources/functions/workflow-resource/resources-submit-workflow-resource.ts:210:29
      at resourcesSubmitWorkflowResource (resources/functions/workflow-resource/resources-submit-workflow-resource.ts:168:21)
      at submit (resources/functions/workflow-resource/resources-submit-workflow-resource.spec.ts:407:5)
      at Object.<anonymous> (resources/functions/workflow-resource/resources-submit-workflow-resource.spec.ts:583:5)


Test Suites: 2 failed, 401 passed, 403 total
Tests:       6 failed, 2919 passed, 2925 total
Snapshots:   0 total
Time:        61.142 s
Ran all test suites.
error: script "test" exited with code 1
Error: Process completed with exit code 1.
