# Gmail and Drive Workflow Scripts

Two Google Apps Script utilities for organizing email attachments in Google Drive and sending a standard message to a configured recipient list.

Built around small, repetitive administrative tasks: keeping supplier documents organized and avoiding manually sending the same message one recipient at a time.

> **Repository scope:** Anonymized examples. Email addresses, supplier information, and Drive folder IDs must be configured before use.

## Scripts

| File | Purpose | Entry point |
| --- | --- | --- |
| `guardado_facturas.gs` | Process unread Gmail messages and organize qualifying attachments in Drive | `procesarCorreosNoLeidos()` |
| `envio_masivo.gs` | Send a separate email to each configured recipient | `enviarCorreoMasivo()` |

## Attachment organization

The attachment-processing routine:

- Identifies known suppliers using their sender email addresses.
- Accepts PDF, Excel, JPEG, and PNG attachments using filename rules.
- Filters out certain image filenames associated with email signatures.
- Adds the supplier name to recognized suppliers' filenames when missing.
- Creates copies in supplier folders and pending-review folders.
- Separates suppliers requiring a delivery-note check.
- Routes unrecognized senders' attachments to an unknown-supplier folder.
- Marks processed messages as read.

Classification uses sender addresses, extensions, and filenames. It does not inspect document contents or verify that an attachment is an invoice.

## Email sending

The sending routine uses a configured recipient list, subject, and plain-text message body. Each recipient receives a separate email. Successful sends and individual errors are recorded in the execution log.

## Configuration and execution

These scripts run in Google Apps Script and use its built-in Gmail, Drive, and email services.

Configure the supplier map, folder IDs, recipient list, and message content before invoking the relevant entry-point function.

The recipient placeholders in the published `envio_masivo.gs` are unquoted. They must be replaced with quoted JavaScript strings before that file can run.

No scheduled trigger is included; scheduling is configured separately in the Apps Script environment.

## Behavior to understand before running

- The attachment routine searches all unread Gmail messages. Messages without qualifying attachments are also marked as read.
- Each qualifying attachment is saved as two independent Drive files.
- Reprocessing a message can create duplicate files.
- Running the email routine sends the configured message again to every listed recipient.
- Neither script includes a preview mode.

## Learning focus

Practical workflow automation, sender-based document routing, Gmail and Drive integration, configurable email sending, and execution logging.

## License

This project's original code is licensed under the [MIT License](LICENSE).
