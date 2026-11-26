# Case Pack – Example Rural Clinic

*Capstone project: Secure Your Organisation · group code `clinic` · fictional organisation for training*

Your group is the new cybersecurity team of Example Rural Clinic. This pack is everything management can tell you on Day 1; your server, its logs and the capture files will tell you the rest. Every name, number and record in it is fictional, and the files on your lab server hold only a sample of the records.

## Ringkasan

> Example Rural Clinic ialah klinik swasta luar bandar di Keningau. Pelayan (server) klinik menyimpan rekod pesakit, iaitu maklumat kesihatan yang sensitif. Kakitangan telah perasan beberapa masalah keselamatan, tetapi tiada sesiapa yang bertanggungjawab. Anda ialah pasukan keselamatan siber yang baharu ditubuhkan; pada 17 Disember, anda akan membentangkan pelan keselamatan 12 bulan kepada lembaga.

## About us

Example Rural Clinic is a private clinic in Keningau with two doctors, a small pharmacy and about 60 patients a day. Many patients come back for long-term conditions such as diabetes and high blood pressure.

- **Staff:** 2 doctors, 5 staff and visiting locum doctors. Nobody works in IT; the Doctor in Charge looks after the computers.
- **IT budget:** about RM 12,000 a year, including the internet and email bill.
- **Why this team now:** the Doctor in Charge has read about clinics losing patient records to ransomware and wants to know where the clinic stands.
- **Your board on 17 December:** the Doctor in Charge, the clinic's business partner and an outside adviser. They want plain answers: what could go wrong for patients, what it would cost, and what to fix first.

## Our people

The staff list from HR, as of 1 December 2026.

| Person (role) | Works | Uses the server for |
| --- | --- | --- |
| Doctor in Charge | Full time; runs the clinic | Patient records, website admin, the remote console |
| Staff Nurse 1 | Full time | Patient records and appointments |
| Pharmacy Assistant | Full time | Prescriptions |
| Reception staff (3) | Shifts; they share one login at the counter | Registering patients |
| Locum doctors | Visiting; they share one login | Patient records |
| Staff Nurse 2 | Left the clinic in March 2025 | — |

The backup box logs in to the server with its own service account.

## Systems and network

Everything sits on one clinic network. An IT contractor set up the server in 2023 and left a one-page handover note.

| Device | Address | Used by |
| --- | --- | --- |
| Router and Wi-Fi | 10.20.0.1 | Everyone; connects the clinic to the internet and looks up website names |
| Server (`clinic-srv`) | 10.20.0.5 | Website, patient records, logs |
| PC 1 | 10.20.0.11 | Doctor in Charge |
| PC 2 | 10.20.0.12 | Nurses' station |
| PC 3 (older) | 10.20.0.13 | Reception counter and pharmacy |
| Backup box | 10.20.0.20 | Copies the server's nightly backup |

- **Website:** `www.clinic.example`, open to the public. Patients send enquiries through it, and staff log in on the same site.
- **The contractor's handover note also lists:** a remote console the Doctor in Charge uses to manage the server, a file-transfer service the backup box uses, and an admin page the contractor used during setup.
- **Email:** cloud email from our internet provider.

## Information we hold

| Information | About whom | Where it is kept |
| --- | --- | --- |
| Patient visits: name, MyKad number, date, reason for the visit | Patients | Server and the shared PC |
| Staff records: name, role, MyKad number | Staff | Server |
| Website enquiry form: name, IC number, email | Patients and members of the public | Sent to the server |
| Laboratory test results | Patients | Arrive by email from the laboratory |

## Suppliers

- **Former IT contractor:** set up the server in 2023. The contract has ended; nobody knows which passwords the contractor still knows.
- **Internet and email provider:** clinic internet and cloud email.
- **Private laboratory:** emails patients' test results to the clinic.
- **Medical supplies distributor:** orders are placed by email.
- **Domain registrar:** holds our website address.

## What staff have noticed

1. The browser shows "Not secure" when staff log in to our website.
2. On Monday 7 December, the nurses' station received an email saying the clinic's account would be closed. Its link opened a page that looked like our website.
3. The same morning, at about 10am, our website stopped responding for around half a minute.
4. Reception staff and locum doctors share logins, and nobody is sure who has admin rights on the server.
5. The server makes a backup every night at 1am, and the backup box copies it each morning. Nobody has ever tried restoring one.
6. In November, a list of passwords from our old records system was found posted online.
7. Patient records are health information. The Doctor in Charge wants to know what the clinic must do if they leak.
