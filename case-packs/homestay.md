# Case Pack – Example Homestay & Tours

*Capstone project: Secure Your Organisation · group code `homestay` · fictional organisation for training*

Your group is the new cybersecurity team of Example Homestay & Tours. This pack is everything management can tell you on Day 1; your server, its logs and the capture files will tell you the rest. Every name, number and record in it is fictional, and the files on your lab server hold only a sample of the records.

## Ringkasan

> Example Homestay & Tours ialah perniagaan homestay dan pelancongan keluarga di Kundasang. Pelayan (server) syarikat menyimpan data tetamu, termasuk nombor MyKad dan nombor pasport tetamu dari luar negara. Kakitangan telah perasan beberapa masalah keselamatan, tetapi tiada sesiapa yang bertanggungjawab. Anda ialah pasukan keselamatan siber yang baharu ditubuhkan; pada 17 Disember, anda akan membentangkan pelan keselamatan 12 bulan kepada lembaga.

## About us

Example Homestay & Tours is a family business in Kundasang with 6 homestay rooms and daily mountain tours. About 1,500 guests a year book online, around a third of them from overseas, mostly Europe.

- **Staff:** 5 staff plus 2–3 interns at a time. Nobody works in IT; the Owner looks after the computers.
- **IT budget:** about RM 8,000 a year, including the internet and email bill.
- **Why this team now:** the Owner has read about data breaches at other tourism businesses and wants to know where the business stands.
- **Your board on 17 December:** the Owner, the Owner's business partner and the company's accountant. They want plain answers: what could go wrong, what it would cost, and what to fix first.

## Our people

The staff list from HR, as of 1 December 2026.

| Person (role) | Works | Uses the server for |
| --- | --- | --- |
| Owner | Full time; runs the business | Website admin, the remote console, reports |
| Front Desk | Full time | Bookings and guest records |
| Tour Guide 1 | Full time | Tour bookings |
| Driver | Part time | Pick-up lists |
| Interns (2–3 at a time) | Seasonal; they share one login | Data entry |
| Tour Guide 2 | Left the company in June 2025 | — |

The backup box logs in to the server with its own service account.

## Systems and network

Everything sits on one office network. An IT contractor set up the server in 2023 and left a one-page handover note.

| Device | Address | Used by |
| --- | --- | --- |
| Office router and Wi-Fi | 10.20.0.1 | Everyone; connects the office to the internet and looks up website names |
| Server (`homestay-srv`) | 10.20.0.5 | Website, records, logs |
| PC 1 | 10.20.0.11 | Owner |
| PC 2 | 10.20.0.12 | Front Desk |
| PC 3 (older) | 10.20.0.13 | Shared by the tour guides and the driver |
| Backup box | 10.20.0.20 | Copies the server's nightly backup |

- **Website:** `www.homestay.example`, open to the public. Guests send enquiries through it, and staff log in on the same site.
- **The contractor's handover note also lists:** a remote console the Owner uses to manage the server, a file-transfer service the backup box uses, and an admin page the contractor used during setup.
- **Email:** cloud email from our internet provider.

## Information we hold

| Information | About whom | Where it is kept |
| --- | --- | --- |
| Guest bookings: name, MyKad or passport number, nationality, email, dates, last 4 digits of the card | Malaysian and foreign guests | Server |
| Staff records: name, role, MyKad number | Staff | Server |
| Website enquiry form: name, IC number, email | Members of the public | Sent to the server |
| Card payments | Guests | Handled by the card terminal provider; we don't store card numbers |

## Suppliers

- **Former IT contractor:** set up the server in 2023. The contract has ended; nobody knows which passwords the contractor still knows.
- **Internet and email provider:** office internet and cloud email.
- **Online booking platform:** sends new bookings to us by email.
- **Card terminal provider:** takes card payments at the front desk.
- **Domain registrar:** holds our website address.

## What staff have noticed

1. The browser shows "Not secure" when staff log in to our website.
2. On Monday 7 December, the Front Desk received an email about a "payment problem" with a booking. Its link opened a page that looked like our website.
3. The same morning, at about 10am, our website stopped responding for around half a minute.
4. The interns share one login, and nobody is sure who still has admin rights on the server.
5. The server makes a backup every night at 1am, and the backup box copies it each morning. Nobody has ever tried restoring one.
6. In November, a list of passwords from our old booking system was found posted online.
7. Many of our guests come from Europe. The Owner wants to know whether European privacy law applies to us.
