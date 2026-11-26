# Case Pack – Example Fishermen's Cooperative

*Capstone project: Secure Your Organisation · group code `coop` · fictional organisation for training*

Your group is the new cybersecurity team of Example Fishermen's Cooperative. This pack is everything management can tell you on Day 1; your server, its logs and the capture files will tell you the rest. Every name, number and record in it is fictional, and the files on your lab server hold only a sample of the records.

## Ringkasan

> Example Fishermen's Cooperative ialah koperasi nelayan di Semporna yang mengeksport hasil laut. Pelayan (server) koperasi menyimpan daftar ahli dan invois pembekal, dan bilik sejuk dipantau oleh sensor yang bersambung ke rangkaian. Kakitangan telah perasan beberapa masalah keselamatan, tetapi tiada sesiapa yang bertanggungjawab. Anda ialah pasukan keselamatan siber yang baharu ditubuhkan; pada 17 Disember, anda akan membentangkan pelan keselamatan 12 bulan kepada lembaga.

## About us

Example Fishermen's Cooperative is owned by about 120 member fishermen in Semporna. It buys their catch, keeps it in cold rooms and exports it, paying suppliers for ice, transport and packaging by internet banking.

- **Staff:** 3 staff, interns at busy times, and a Chairman and Treasurer elected by the members. Nobody works in IT.
- **IT budget:** about RM 10,000 a year, including the internet and email bill.
- **Why this team now:** another cooperative nearby lost money to a fake invoice, and the members want to know where theirs stands.
- **Your board on 17 December:** the Chairman, the Treasurer and two members' representatives. They want plain answers: what could go wrong, what it would cost the members, and what to fix first.

## Our people

The staff list from HR, as of 1 December 2026.

| Person (role) | Works | Uses the server for |
| --- | --- | --- |
| Chairman | Part time; elected | Reports, website admin, the remote console |
| Treasurer | Part time; elected | Invoices and payments |
| Export Clerk | Full time | Export documents |
| Interns | Busy seasons; they share one login | Data entry |
| Clerk 2 | Left the cooperative in January 2026 | — |

The backup box and the cold-room sensors each log in to the server with their own service account.

## Systems and network

Everything sits on one office network. An IT contractor set up the server in 2023 and left a one-page handover note.

| Device | Address | Used by |
| --- | --- | --- |
| Office router and Wi-Fi | 10.20.0.1 | Everyone; connects the office to the internet and looks up website names |
| Server (`coop-srv`) | 10.20.0.5 | Website, member register, invoices, logs |
| PC 1 | 10.20.0.11 | Chairman |
| PC 2 | 10.20.0.12 | Treasurer |
| PC 3 (older) | 10.20.0.13 | Export Clerk and interns |
| Backup box | 10.20.0.20 | Copies the server's nightly backup |
| Cold-room sensors | — | Send temperature readings to the server |

- **Website:** `www.coop.example`, open to the public. Buyers and members send enquiries through it, and staff log in on the same site.
- **The contractor's handover note also lists:** a remote console the Chairman uses to manage the server, a file-transfer service the backup box uses, and an admin page the contractor used during setup.
- **Email:** cloud email from our internet provider.

## Information we hold

| Information | About whom | Where it is kept |
| --- | --- | --- |
| Member register: name, MyKad number, boat registration, shares | About 120 members | Server |
| Supplier invoices: amounts, due dates, payment instructions | Suppliers | Server; paid by internet banking |
| Staff records: name, role, MyKad number | Staff | Server |
| Website enquiry form: name, IC number, email | Buyers, members and the public | Sent to the server |
| Cold-room temperature readings | — | Server |

## Suppliers

- **Former IT contractor:** set up the server in 2023. The contract has ended; nobody knows which passwords the contractor still knows.
- **Internet and email provider:** office internet and cloud email.
- **Supplier A (ice), Supplier B (cold-chain logistics) and Supplier C (packaging):** send their invoices by email.
- **Sensor vendor:** installed the cold-room sensors in 2024.
- **Bank:** internet banking for paying suppliers and members.

## What staff have noticed

1. The browser shows "Not secure" when staff log in to our website.
2. On Monday 7 December, the Treasurer received an email about "new supplier payment details". Its link opened a page that looked like ours.
3. The same morning, at about 10am, our website stopped responding for around half a minute.
4. The interns share one login, and nobody is sure who has admin rights on the server.
5. The server makes a backup every night at 1am, and the backup box copies it each morning. Nobody has ever tried restoring one.
6. In November, a list of passwords from our old records system was found posted online.
7. If the cold-room sensors stop reporting, nobody notices until the stock spoils.
