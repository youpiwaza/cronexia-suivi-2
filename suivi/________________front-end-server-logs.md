✔ Parse Configuration
✔ Generate outputs
vite v8.1.4 building ssr environment for production...
transforming (1872) src/routes/components/cronexia/calendar/ManageCalendars.svelte4:30:02 PM [vite-plugin-svelte] src/routes/components/cronexia/rights-admin-config-po/AdminRightConfigPagePo.svelte:41:54 This reference only captures the initial value of `absenceRight`. Did you mean to reference it inside a derived instead?
https://svelte.dev/e/state_referenced_locally
39:   // 🧺 Variables
40:   // * Départ : date d'effet la plus récente. Pas l'index 0.
41:   let idArVersion = $state(resolveAdminRightVersionId(absenceRight, ''));
                                                                      ^
42:
43:   // * Si le droit change et que l'id courant n'y est pas, revenir à la plus récente.
transforming (1886) src/routes/components/materials/MdOutlinedSvelecte.svelte4:30:03 PM [vite-plugin-svelte] src/routes/components/cronexia/rights-admin-config2/AdminRightConfigPage.svelte:41:54 This reference only captures the initial value of `absenceRight`. Did you mean to reference it inside a derived instead?
https://svelte.dev/e/state_referenced_locally
39:   // 🧺 Variables
40:   // * Départ : date d'effet la plus récente. Pas l'index 0.
41:   let idArVersion = $state(resolveAdminRightVersionId(absenceRight, ''));
                                                                      ^
42:
43:   // * Si le droit change et que l'id courant n'y est pas, revenir à la plus récente.
transforming (2812) src/routes/components/cronexia/collective-schedule/CollectiveScheduleGrid.svelte4:30:07 PM [vite-plugin-svelte] src/routes/components/cronexia/rights-hr-collective/HrCollectiveRightsTable.svelte:45:4 This reference only captures the initial value of `display`. Did you mean to reference it inside a derived instead?
https://svelte.dev/e/state_referenced_locally
43:   // * Départ : aucune ligne cochée.
44:   let selectedLineIds = $state<string[]>(
45:     display.groups
               ^
46:       .flatMap((group) => group.lines)
47:       .filter((line) => line.checked)
✓ 4478 modules transformed.
vite v8.1.4 building client environment for production...
transforming (1204) src/routes/components/common/ThemeColorPicker.svelte4:30:22 PM [vite-plugin-svelte] src/routes/components/cronexia/rights-admin-config-po/AdminRightConfigPagePo.svelte:41:54 This reference only captures the initial value of `absenceRight`. Did you mean to reference it inside a derived instead?
https://svelte.dev/e/state_referenced_locally
39:   // 🧺 Variables
40:   // * Départ : date d'effet la plus récente. Pas l'index 0.
41:   let idArVersion = $state(resolveAdminRightVersionId(absenceRight, ''));
                                                                      ^
42:
43:   // * Si le droit change et que l'id courant n'y est pas, revenir à la plus récente.
transforming (1252) src/routes/(app)/(without-filters)/demo/components/form/CronexiaForm.svelte4:30:23 PM [vite-plugin-svelte] src/routes/components/cronexia/rights-admin-config2/AdminRightConfigPage.svelte:41:54 This reference only captures the initial value of `absenceRight`. Did you mean to reference it inside a derived instead?
https://svelte.dev/e/state_referenced_locally
39:   // 🧺 Variables
40:   // * Départ : date d'effet la plus récente. Pas l'index 0.
41:   let idArVersion = $state(resolveAdminRightVersionId(absenceRight, ''));
                                                                      ^
42:
43:   // * Si le droit change et que l'id courant n'y est pas, revenir à la plus récente.
transforming (2008) src/routes/components/common/widgets/WidgetValidationDemandes.svelte4:30:27 PM [vite-plugin-svelte] src/routes/components/cronexia/rights-hr-collective/HrCollectiveRightsTable.svelte:45:4 This reference only captures the initial value of `display`. Did you mean to reference it inside a derived instead?
https://svelte.dev/e/state_referenced_locally
43:   // * Départ : aucune ligne cochée.
44:   let selectedLineIds = $state<string[]>(
45:     display.groups
               ^
46:       .flatMap((group) => group.lines)
47:       .filter((line) => line.checked)
✓ 4404 modules transformed.
computing gzip size...
