# SOS Saha

<p><a href="README.md"><img src="https://img.shields.io/badge/TR-T%C3%BCrk%C3%A7e-d9dcd6?style=for-the-badge&labelColor=8a9097" alt="Türkçe"></a> <img src="https://img.shields.io/badge/EN-English-0b7a52?style=for-the-badge" alt="English"></p>

**SOS Saha** · 2024 – present · product developer

A field app for stores using Mikro ERP: count stock without stopping sales and transfer the result to the ERP with verification. It started in 2024 as an in-house counting tool and became a product other businesses can install in 2026. [Interactive demo](https://tunasonmez.com/saha-demo.html) (in Turkish).

- **Counting:** Operators pick their name and sign in with a PIN, then scan barcodes. Several phones can join the same count; quantities of the same item in different places are summed.
- **Counting during sales:** Besides the normal count, a dynamic count works while the store stays open.
- **Offline:** Scanning continues without a connection; records wait on the phone and are sent once when the connection returns.
- **Closing & transfer:** Over/short summary, hold-to-confirm transfer, extra approval for large differences; results go to the ERP via API and each line is verified.
- **Admin:** An in-store server manages devices, operators, permissions, counts and backups. Phones pair with the server using a one-time QR code.

**Result:** A live count of about **1,300 lines** in a store that stayed open, transferred and verified in Mikro ERP.

**How I built it:** With AI coding agents — work split into roles (Android, server, testing), an acceptance checklist for every release, and every release tested on a real device.

**Stack:** Kotlin · Jetpack Compose · Room · WorkManager · CameraX + ML Kit · .NET Windows service · SQLite · Mikro ERP API

> SOS Saha is a commercial product; source code is not shared. Store, product and person names in the screenshots are fake.
