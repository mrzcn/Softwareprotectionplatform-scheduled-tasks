# Software Protection Platform scheduled tasks

This repository contains three Task Scheduler XML files for tasks under:

`\Microsoft\Windows\SoftwareProtectionPlatform`

The README originally associated these files with a missing-task error (`Security-SPP`, event ID `16385`, error `0x80070002`). That event alone does not establish that a missing scheduled task is the cause. Check the task state and Windows diagnostics before importing anything.

## Included tasks

| File | Task | Trigger defined in the XML |
| --- | --- | --- |
| `SvcRestartTask.xml` | `SvcRestartTask` | Daily schedule |
| `SvcRestartTaskLogon.xml` | `SvcRestartTaskLogon` | User logon |
| `SvcRestartTaskNetwork.xml` | `SvcRestartTaskNetwork` | Network-profile event |

The task definitions identify the `Microsoft\Windows\SoftwareProtectionPlatform` folder. This repository does not document a tested Windows version, provide a compatibility matrix, or establish the provenance of the XML files. Compare them with the definitions on the target Windows installation before use; prefer Windows' supported repair or recovery process when available.

## Before importing

1. Confirm that the corresponding task is actually missing and that the XML matches the target Windows version.
2. Back up the existing task definitions or create an appropriate system restore point.
3. Open each XML file as text and confirm its task URI and triggers. Do not overwrite an existing task unless you have backed it up and understand the effect.

## Import and verify

If you decide the files are appropriate for your system, open Task Scheduler, select the `Microsoft\Windows\SoftwareProtectionPlatform` task folder, and use **Import Task** for only the missing task. Review the task name, path, and triggers before saving. Task registration can depend on Windows version and system permissions; stop if Windows reports an access or compatibility error rather than bypassing it.

After import, verify that the task appears in the expected folder and inspect its history and subsequent `Security-SPP` events. If the result is worse, remove only the task you imported or restore the backup you made; do not delete or replace unrelated system tasks.

## License / Lisans

The README text is released under CC0 1.0 (public domain). The XML files are exports of Windows' own scheduled-task definitions; they belong to Microsoft and are shared here only to help restore missing tasks.

README metni CC0 1.0 ile kamu malına bırakılmıştır. XML dosyaları Windows'un kendi zamanlanmış görev tanımlarının dışa aktarımıdır; Microsoft'a aittir ve burada yalnızca eksik görevleri geri yüklemeye yardım için paylaşılır.
