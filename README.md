# JML Automation Pipeline: SailPoint IdentityIQ Joiner Workflow

**Week 6 Project, IAM Engineer Mentorship Program**

## Overview

Companies lose real time and money when new hire provisioning is handled by hand. Someone in IT has to notice a new employee showed up in the HR system, then manually create accounts, assign a department, and send a notification. That process is slow, inconsistent, and easy to forget a step on.

This project builds an automated Joiner pipeline in SailPoint IdentityIQ. When a new employee record appears in the HR source, the system automatically reads their department, logs that information, and sends a notification, all without a human touching a keyboard.

## Business Problem

Manual joiner processing means new hires wait longer than necessary for access, and IT staff spend time on repetitive account setup instead of higher value work. A working JML (Joiner, Mover, Leaver) pipeline is one of the most commonly requested skills in IAM engineering job postings, and it is the clearest way to demonstrate the difference between an IAM administrator and an IAM engineer.

## Solution Architecture

Two pieces work together in IdentityIQ:

**Business Process (the recipe).** A four step flowchart named `Joiner Provisioning Process`:

1. **Start**, the entry point
2. **Check Department Attribute**, a Generic Step running a BeanShell script that looks up the new identity object and reads its department attribute
3. **Notify**, a script based notification step that builds an email in memory and sends it directly
4. **Stop**, the exit point

**Lifecycle Event (the doorbell).** IdentityIQ ships with a built in `Joiner` trigger, type `Create`, that fires whenever a brand new identity record is created. It was disabled by default. It was enabled and pointed at `Joiner Provisioning Process`, so any new identity created in the system automatically launches the recipe above.

Data source: a CSV file (`hr_source_test_data.csv`) simulating an HR feed, aggregated into IdentityIQ through a source called Northfield HR Source.

Below is the build sequence, from opening the process designer to a complete four step flowchart.

![Setup menu open](screenshots/01_setup_menu_open.png)
![Setup dropdown business processes and lifecycle events](screenshots/02_setup_dropdown_business_processes_and_lifecycle_events.png)
![Business process list view](screenshots/03_business_process_list_view.png)
![Business process type options](screenshots/04_business_process_type_options.png)
![Process type identity lifecycle selected](screenshots/05_process_type_identity_lifecycle_selected.png)
![Process designer blank canvas](screenshots/06_process_designer_blank_canvas.png)
![Add step options](screenshots/07_add_step_options.png)
![Start step added](screenshots/08_start_step_added.png)
![Generic step added](screenshots/09_generic_step_added.png)
![Start connected to generic step](screenshots/10_start_connected_to_generic_step.png)
![Generic step configuration panel](screenshots/11_generic_step_configuration_panel.png)
![Generic step script field revealed](screenshots/12_generic_step_script_field_revealed.png)
![Script editor opened](screenshots/13_script_editor_opened.png)
![Check department script written](screenshots/14_check_department_script_written.png)
![Check department step saved](screenshots/15_check_department_step_saved.png)
![Notify step added and connected](screenshots/16_notify_step_added_and_connected.png)
![Notify step configuration panel](screenshots/17_notify_step_configuration_panel.png)
![Notify arguments tab](screenshots/18_notify_arguments_tab.png)
![Notify advanced arguments](screenshots/19_notify_advanced_arguments.png)
![Notify arguments full list](screenshots/20_notify_arguments_full_list.png)
![Notify scheme configured](screenshots/21_notify_scheme_configured.png)
![Stop step added full flow](screenshots/22_stop_step_added_full_flow.png)

## What Went Wrong and How I Fixed It

Real engineering work is not a straight line, and this project was not either. Here is the actual path from a working looking flowchart to a confirmed, working automation.

**Lost work from a session timeout.** After building the full flowchart the first time, a slow save combined with a browser refresh caused a logout mid save. The Business Process's cover page persisted, but the flowchart steps did not. Fix: rebuilt the process, saving after every single step addition instead of waiting until the end, an incremental save habit that held for the rest of the build.

![Process designer empty after session timeout](screenshots/23_process_designer_empty_after_session_timeout.png)
![Start step rebuilt](screenshots/24_start_step_rebuilt.png)
![Check department step rebuilt](screenshots/25_check_department_step_rebuilt.png)
![Incremental save confirmed](screenshots/26_incremental_save_confirmed.png)
![Notify step rebuilt](screenshots/27_notify_step_rebuilt.png)
![Stop step rebuilt full flow](screenshots/28_stop_step_rebuilt_full_flow.png)

**Manual testing tools proved unreliable.** Before wiring up the Lifecycle Event, several manual workflow launch approaches were attempted and ruled out: the Object Browser debug tool only supports New and Delete on Workflow objects, a guessed URL for launching a workflow returned a 404, no Task type in the New Task menu supports launching a workflow directly, and a hand written BeanShell Rule calling `Workflower.launch()` directly failed with generic server errors twice. Decision: stop trying to force an isolated manual launch and test the real trigger path end to end instead.

![Settings gear menu](screenshots/29_settings_gear_menu.png)
![Administrator console](screenshots/30_administrator_console.png)
![Debug page](screenshots/31_debug_page.png)
![Object browser type dropdown](screenshots/32_object_browser_type_dropdown.png)
![Workflow object list](screenshots/33_workflow_object_list.png)
![Workflow action options](screenshots/34_workflow_action_options.png)
![Workflow launcher attempt](screenshots/35_workflow_launcher_attempt.png)
![Setup tasks page](screenshots/36_setup_tasks_page.png)
![New task type selection](screenshots/37_new_task_type_selection.png)
![Debug run rule area](screenshots/38_debug_run_rule_area.png)
![Rule object type selected](screenshots/39_rule_object_type_selected.png)
![New rule editor](screenshots/40_new_rule_editor.png)
![Test rule saved](screenshots/41_test_rule_saved.png)
![Test rule save error](screenshots/42_test_rule_save_error.png)
![Test rule save retry](screenshots/43_test_rule_save_retry.png)

**Discovery: aggregation does not evaluate lifecycle events.** The first real test identity was created successfully by an aggregation run, but no workflow execution appeared anywhere in the logs or the identity's own tabs. Investigation revealed that account aggregation only creates and updates identity data. Lifecycle Event evaluation happens during a separate Identity Refresh task, and specifically requires a checkbox called Process events, found only by scrolling past the visible portion of the Refresh Identity Cube task's options. Once that checkbox was enabled and the refresh was rerun, the Lifecycle Event fired for the first time, confirmed by a new "Joiner: [name]" entry appearing in Task Results.

![Lifecycle events page](screenshots/44_lifecycle_events_page.png)
![Joiner lifecycle event details](screenshots/45_joiner_lifecycle_event_details.png)
![Joiner lifecycle event configured](screenshots/46_joiner_lifecycle_event_configured.png)
![Lifecycle event saved](screenshots/47_lifecycle_event_saved.png)
![CSV new test row added](screenshots/48_csv_new_test_row_added.png)
![CSV row corrected](screenshots/48b_csv_row_corrected.png)
![Tasks page before aggregation](screenshots/49_tasks_page_before_aggregation.png)
![Aggregation task details](screenshots/50_aggregation_task_details.png)
![Task results tab](screenshots/51_task_results_tab.png)
![Aggregation result details](screenshots/52_aggregation_result_details.png)
![Timothy Chen identity record](screenshots/53_timothy_chen_identity_record.png)
![Timothy Chen history tab](screenshots/54_timothy_chen_history_tab.png)
![Timothy Chen events tab](screenshots/55_timothy_chen_events_tab.png)
![Task results workflow search](screenshots/56_task_results_workflow_search.png)
![Aggregation options lifecycle check](screenshots/57_aggregation_options_lifecycle_check.png)
![Refresh identity cube task](screenshots/58_refresh_identity_cube_task.png)
![Refresh identity cube execution](screenshots/59_refresh_identity_cube_execution.png)

**Bug 1: undefined identity variable.** The first real workflow execution failed at the Check Department Attribute step with `Attempt to resolve method: getAttribute() on undefined variable or class name: identity`. The original script assumed a variable named `identity` would be automatically available. In reality, the process only receives `identityName`, a plain string. Fix: added `identityName` as an explicit step argument, then rewrote the script to look up the full identity object using `context.getObjectByName(Identity.class, identityName)` before calling `.getAttribute()`.

![Task results after refresh](screenshots/60_task_results_after_refresh.png)
![Timothy Chen attributes tab](screenshots/61_timothy_chen_attributes_tab.png)
![Task results joiner Timothy fail](screenshots/62_task_results_joiner_timothy_fail.png)
![Joiner Timothy error details](screenshots/63_joiner_timothy_error_details.png)
![Check department arguments tab](screenshots/64_check_department_arguments_tab.png)
![Check department new argument added](screenshots/65_check_department_new_argument_added.png)
![Check department script corrected](screenshots/66_check_department_script_corrected.png)

**Bug 2: undefined plan argument in the Notify step.** With Bug 1 fixed, the next test run progressed further but failed at the Notify step with `Undefined argument: plan`. IdentityIQ's built in `sendMultipleNotifications` function ships with several pre wired arguments built for a more complex use case than a simple Joiner notification, including scripts that reference a provisioning plan object this simplified process never generates. Fix attempted in stages: first correcting the `userEmail` script, which revealed a second, unfixed reference (`managerEmail`) still pointing at the same undefined variable. Ultimately resolved by removing every default argument except `identityName`, `userEmail`, and `notificationScheme`, and rewriting `userEmail` as a self contained script that builds the address directly.

**Unrelated finding: correlation matched a new account to an existing identity.** One test run showed no Joiner event at all, not even a failure. Investigating the aggregation result showed "Identities updated: 1" instead of "Identities created: 1." The new account had been correlated into an existing identity from earlier testing that shared the same first name, rather than creating a new identity record. This was not a bug in the workflow or trigger, it was a data collision in test data. Subsequent tests used names that had never appeared in the source file before, which resolved it immediately.

**Bug 3: missing email template.** With the argument list cleaned up, the next run progressed even further, reaching the Notify step's actual execution, and failed with `Unable to find email template named[userEmailTemplate]`. IdentityIQ's built in notification function requires a saved Email Template object to reference, even when only sending a basic user level notification. Rather than hunting for or creating a template object, the Notify step's Action was switched from Call Method to Script, replacing the built in function entirely with a short script that builds an EmailTemplate object in memory and sends it directly via `context.sendEmailNotification()`, bypassing the named template lookup altogether.

**Final result.** After all three fixes, a fresh test identity (Sofia Renwick) was added to the CSV source, aggregated, and refreshed. The Joiner Lifecycle Event fired automatically, launched the Business Process, correctly read her department attribute, and sent the notification successfully. Task Results showed a full green Success status.

![Joiner Sofia success](screenshots/67_joiner_sofia_success.png)
![Sofia identity department confirmed](screenshots/68_sofia_identity_department_confirmed.png)
![Sofia events tab](screenshots/69_sofia_events_tab.png)

## Results

| Metric | Value |
| --- | --- |
| Business Process steps built | 4 (Start, Generic Step, Notify, Stop) |
| Lifecycle Event enabled | Joiner, type Create |
| Root causes diagnosed and fixed | 3 (undefined identity variable, undefined plan argument, missing email template) |
| Unrelated data issue diagnosed | 1 (correlation collision on duplicate first name) |
| Final end to end test result | Success |
| Screenshots documenting the process | 69 |

## Skills Demonstrated

- SailPoint IdentityIQ Business Process design using the Process Designer's visual flowchart builder
- BeanShell scripting for identity lookups, attribute access, and direct email construction inside workflow steps
- Lifecycle Event configuration and the distinction between account aggregation and identity refresh
- Reading and correctly interpreting IdentityIQ error messages to trace each failure to its actual root cause rather than guessing
- Distinguishing an application bug from a test data collision, and correctly diagnosing which was which
- Recovery from data loss through an incremental save discipline
- Persistence through repeated failed test runs, each one narrowing the problem further, until a clean success

## Resume Bullet

*Designed and deployed a fully automated SailPoint IdentityIQ Joiner pipeline combining a custom Business Process with a Lifecycle Event trigger; independently diagnosed and resolved three distinct root causes across BeanShell scripting, workflow argument handling, and email notification configuration to achieve a complete, verified end to end automation.*
