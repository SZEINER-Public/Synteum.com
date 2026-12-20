[Synteum documentation](../../README.md) / [AI connector and API](README.md)

# Updates and availability

What happens when Synteum installs an update, and how the service and the dashboard stay available.

Last updated: 2026-11-28

Synteum tests every update when it goes live and checks the service between updates. The dashboard handles short interruptions by itself.

- Updates of the website and the API go live without downtime. While the new version starts, requests wait and do not fail.
- After each update, a health test runs. If it fails, the previous version comes back automatically.
- Every minute, a check calls the public health address of the website and the API. If the service does not answer, the team gets an alert by mail.
- If the service is briefly unreachable, the dashboard waits and reconnects by itself.
- An update applies its data changes before the new version starts. These changes add new tables and fields and remove none of your data.
