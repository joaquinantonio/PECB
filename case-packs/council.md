# Case Pack – Example District Council

*Capstone project: Secure Your Organisation · group code `council` · fictional organisation for training*

Your group is the new cybersecurity team of Example District Council. This pack is everything management can tell you on Day 1; your server, its logs and the capture files will tell you the rest. Every name, number and record in it is fictional, and the files on your lab server hold only a sample of the records.

## Ringkasan

> Example District Council ialah pihak berkuasa tempatan (sebuah badan awam) bagi sebuah daerah rekaan di Sabah. Pelayan (server) majlis menyimpan permohonan lesen penduduk, dan majlis mengendalikan portal awam serta akaun media sosial. Kakitangan telah perasan beberapa masalah keselamatan, tetapi tiada sesiapa yang bertanggungjawab. Anda ialah pasukan keselamatan siber yang baharu ditubuhkan; pada 17 Disember, anda akan membentangkan pelan keselamatan 12 bulan kepada lembaga.

## About us

Example District Council is the local authority for a fictional district in Sabah, a public body. It issues business, hawker and signboard licences, runs a public services portal and posts council news on social media.

- **Staff:** about 40, including one Web Administrator who looks after the server, the portal and social media.
- **IT budget:** about RM 25,000 a year, spent through government procurement rules.
- **Why this team now:** another council's website was defaced last year, and the Council Secretary wants to know where this one stands.
- **Your board on 17 December:** the Council Secretary and the heads of department. They want plain answers: what could go wrong for residents, what it would cost, and what to fix first.

## Our people

The people who use the server, from HR's list as of 1 December 2026.

| Person (role) | Works | Uses the server for |
| --- | --- | --- |
| Council Secretary | Full time; head of administration | Reports, the remote console |
| Web Administrator | Full time | The server, the portal, the website and social media |
| Licensing Clerk | Full time | Licence applications |
| Public kiosk in the lobby | Used by the public; one shared login | Checking application status |
| Clerk 2 | Left the council in October 2025 | — |

The backup box and the CCTV recorder each log in to the server with their own service account.

## Systems and network

The council office sits on one network. An IT contractor set up the server in 2023 and left a one-page handover note.

| Device | Address | Used by |
| --- | --- | --- |
| Office router and Wi-Fi | 10.20.0.1 | Everyone; connects the office to the internet and looks up website names |
| Server (`council-srv`) | 10.20.0.5 | Portal and website, licence records, logs |
| PC 1 | 10.20.0.11 | Council Secretary |
| PC 2 | 10.20.0.12 | Web Administrator |
| PC 3 (older) | 10.20.0.13 | Licensing counter |
| Backup box | 10.20.0.20 | Copies the server's nightly backup |
| Lobby kiosk and CCTV recorder | — | The public; lobby recordings |

- **Portal and website:** `www.council.example`, open to the public. Residents send enquiries through it, and staff log in on the same site.
- **The contractor's handover note also lists:** a remote console the Council Secretary uses to manage the server, a file-transfer service the backup box uses, and an admin page the contractor used during setup.
- **Email:** cloud email from our internet provider.

## Information we hold

| Information | About whom | Where it is kept |
| --- | --- | --- |
| Licence applications: name, MyKad number, village, application, decision | Residents and business owners | Server |
| Staff records: name, role, MyKad number | Staff | Server |
| Website enquiry form: name, IC number, email | Residents | Sent to the server |
| CCTV recordings of the lobby | Visitors | Server |
| Council social media accounts | — | Run by the Web Administrator |

## Suppliers

- **Former IT contractor:** set up the server in 2023. The contract has ended; nobody knows which passwords the contractor still knows.
- **CCTV maintenance contractor:** looks after the lobby cameras and recorder.
- **Digital agency:** helps with social media campaigns and has access to the council's accounts.
- **Bank:** collects licence fees online.
- **Internet and email provider:** office internet and cloud email.

## What staff have noticed

1. The browser shows "Not secure" when staff log in to our portal.
2. On Monday 7 December, the Web Administrator received an email about "licence renewal payments". Its link opened a site that looked like the council's.
3. The same morning, at about 10am, the portal stopped responding for around half a minute.
4. The lobby kiosk uses one shared login, and nobody is sure who has admin rights on the server.
5. The server makes a backup every night at 1am, and the backup box copies it each morning. Nobody has ever tried restoring one.
6. In November, a list of passwords from our old licensing system was found posted online.
7. The council is a public body. Staff are not sure which data protection rules apply to it.
