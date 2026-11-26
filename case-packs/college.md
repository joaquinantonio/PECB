# Case Pack – Example Private College

*Capstone project: Secure Your Organisation · group code `college` · fictional organisation for training*

Your group is the new cybersecurity team of Example Private College. This pack is everything management can tell you on Day 1; your server, its logs and the capture files will tell you the rest. Every name, number and record in it is fictional, and the files on your lab server hold only a sample of the records.

## Ringkasan

> Example Private College ialah kolej swasta di Kota Kinabalu dengan kira-kira 400 orang pelajar. Pelayan (server) kolej menyimpan rekod pelajar, dan platform pembelajaran dalam talian dikendalikan oleh pembekal luar. Kakitangan telah perasan beberapa masalah keselamatan, tetapi tiada sesiapa yang bertanggungjawab. Anda ialah pasukan keselamatan siber yang baharu ditubuhkan; pada 17 Disember, anda akan membentangkan pelan keselamatan 12 bulan kepada lembaga.

## About us

Example Private College in Kota Kinabalu teaches about 400 diploma students in IT, networking and business IT. It runs an online learning platform where students submit coursework and see their results.

- **Staff:** about 25, including one IT Officer who looks after the server, the website and the platform.
- **IT budget:** about RM 40,000 a year, including the platform supplier's fee.
- **Why this team now:** another college had its students' results leaked last year, and the Principal wants to know where this one stands.
- **Your board on 17 December:** the Principal, the Registrar and the Finance Manager. They want plain answers: what could go wrong for students, what it would cost, and what to fix first.

## Our people

The people who use the server, from HR's list as of 1 December 2026.

| Person (role) | Works | Uses the server for |
| --- | --- | --- |
| Registrar | Full time | Student records, website admin, the remote console |
| IT Officer | Full time; the only IT staff | The server, the website and the learning platform |
| Lecturer 1 | Full time | Marks and course material |
| Visitors and students | They share one guest login in the library | Course material |
| Lecturer 2 | Left the college in August 2025 | — |

The backup box and the learning platform each log in to the server with their own service account.

## Systems and network

The office machines sit on one network; students use a separate campus Wi-Fi. An IT contractor set up the server in 2023 and left a one-page handover note.

| Device | Address | Used by |
| --- | --- | --- |
| Office router and Wi-Fi | 10.20.0.1 | Office staff; connects the office to the internet and looks up website names |
| Server (`college-srv`) | 10.20.0.5 | Website, student records, logs |
| PC 1 | 10.20.0.11 | Registrar |
| PC 2 | 10.20.0.12 | IT Officer |
| PC 3 (older) | 10.20.0.13 | Lecturers' room |
| Backup box | 10.20.0.20 | Copies the server's nightly backup |

- **Website:** `www.college.example`, open to the public. Future students send enquiries through it, and staff log in on the same site.
- **The contractor's handover note also lists:** a remote console the Registrar uses to manage the server, a file-transfer service the backup box uses, and an admin page the contractor used during setup.
- **Email:** cloud email from our internet provider.

## Information we hold

| Information | About whom | Where it is kept |
| --- | --- | --- |
| Student records: name, MyKad number, programme, results, email | About 400 students | Server |
| Coursework and platform accounts | Students and lecturers | The learning platform supplier's systems |
| Staff records: name, role, MyKad number | Staff | Server |
| Website enquiry form: name, IC number, email | Future students | Sent to the server |
| Student fee payments | Students and parents | Handled by the payment gateway |

## Suppliers

- **Former IT contractor:** set up the server in 2023. The contract has ended; nobody knows which passwords the contractor still knows.
- **Learning platform supplier:** runs the platform and connects it to our server.
- **Payment gateway:** collects student fees online.
- **Internet and email provider:** office internet, campus Wi-Fi and cloud email.
- **Domain registrar:** holds our website address.

## What staff have noticed

1. The browser shows "Not secure" when staff log in to our website.
2. On Monday 7 December, the IT Officer received an email about "renewing the college's website address". Its link opened a site whose name is very close to ours.
3. The same morning, at about 10am, our website stopped responding for around half a minute.
4. Visitors and students share one guest login, and nobody is sure how many people have admin rights on the server.
5. The server makes a backup every night at 1am, and the backup box copies it each morning. Nobody has ever tried restoring one.
6. In November, a list of passwords from our old student system was found posted online.
7. Students and staff use their own laptops and phones, and the learning platform is run by an outside supplier. Nobody has checked what the supplier can see.
