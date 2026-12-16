
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=300&color=0:020617,25:312E81,50:7C3AED,75:DB2777,100:020617&text=MOVIE%20MAGIC&fontSize=65&fontColor=FFFFFF&stroke=E879F9&strokeWidth=1&animation=fadeIn&desc=THE%20FUTURE%20OF%20CINEMA%20BOOKING&descSize=16&descAlignY=72"/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=22&duration=2800&pause=900&color=C084FC&center=true&vCenter=true&width=750&lines=NEXT-GEN+CINEMA+EXPERIENCE;CLOUD+POWERED+BOOKING;DISCOVER+%E2%80%A2+RESERVE+%E2%80%A2+EXPERIENCE;ENGINEERED+WITH+AWS" alt="Animated project introduction"/>

<br/>

[![Live Experience](https://img.shields.io/badge/◈_ENTER_THE_EXPERIENCE-7C3AED?style=for-the-badge&logoColor=white)](http://moviemagicbooking.duckdns.org)
[![Cloud Infrastructure](https://img.shields.io/badge/☁_AWS_CLOUD-0F172A?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900)](https://aws.amazon.com/)

![Architecture](https://img.shields.io/badge/ARCHITECTURE-CLOUD_NATIVE-8B5CF6?style=flat-square)
![Interface](https://img.shields.io/badge/INTERFACE-GLASSMORPHISM-EC4899?style=flat-square)
![Project](https://img.shields.io/badge/PROJECT-AWS_CAPSTONE-06B6D4?style=flat-square)

</div>

<img width="100%" height="3" src="https://capsule-render.vercel.app/api?type=rect&color=0:06B6D4,50:8B5CF6,100:EC4899&height=3"/>

## ◈ 01 — THE EXPERIENCE

> **Cinema is more than a movie. It's an experience.**

Movie Magic is a futuristic, cloud-powered movie ticket booking platform that brings together cinematic visuals, intelligent seat reservation and scalable AWS infrastructure.

Built with a glassmorphism-inspired interface, vibrant gradients and immersive movie discovery, the platform transforms traditional ticket booking into a modern digital experience.

<div align="center">

| 🎬 DISCOVER | 💺 RESERVE | 🎟️ EXPERIENCE |
| :---: | :---: | :---: |
| Explore Movies | Select Your Seats | Generate Digital Tickets |
| Location & Genre Filters | Transactional Booking | QR Code & Email Alerts |

</div>

## ◈ 02 — LIVE APPLICATION

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:0F172A,50:581C87,100:831843&height=120&text=YOUR%20CINEMA.%20YOUR%20SEAT.&fontSize=26&fontColor=FFFFFF"/>

<br/>

[![Open Application](https://img.shields.io/badge/▶_LAUNCH_MOVIE_MAGIC-FF007F?style=for-the-badge&logo=googlechrome&logoColor=white)](http://moviemagicbooking.duckdns.org)

`moviemagicbooking.duckdns.org`

**Hosted on Amazon EC2**

</div>

## ◈ 03 — FEATURE MATRIX

<table>
<tr>
<td width="50%" align="center">

### 🔮 Cinematic Interface

![UI](https://img.shields.io/badge/GLASS_UI-8B5CF6?style=for-the-badge)

Glass-inspired cards, dark aesthetics, gradient accents and immersive movie discovery.

</td>
<td width="50%" align="center">

### 🔐 Authentication

![Auth](https://img.shields.io/badge/SECURE_AUTH-06B6D4?style=for-the-badge)

User registration, hashed passwords, session management and CSRF protection.

</td>
</tr>
<tr>
<td align="center">

### 💺 Smart Reservations

![Seats](https://img.shields.io/badge/SMART_BOOKING-EC4899?style=for-the-badge)

Interactive seat selection with transactional reservation logic.

</td>
<td align="center">

### 🎟️ Digital Tickets

![Tickets](https://img.shields.io/badge/QR_TICKETS-7C3AED?style=for-the-badge)

Booking confirmation, QR code generation and booking history.

</td>
</tr>
<tr>
<td align="center">

### 📡 Cloud Notifications

![SNS](https://img.shields.io/badge/AMAZON_SNS-DB2777?style=for-the-badge)

Email notifications through configured Amazon SNS subscribers.

</td>
<td align="center">

### 📊 Cloud Monitoring

![CloudWatch](https://img.shields.io/badge/CLOUDWATCH-9333EA?style=for-the-badge)

Centralized access logs, error logs and resource monitoring.

</td>
</tr>
</table>

## ◈ 04 — TECHNOLOGY UNIVERSE

<div align="center">

<img src="https://skillicons.dev/icons?i=python,flask,html,css,js,aws,nginx,linux,git,github,vscode&theme=dark&perline=6"/>

<br/><br/>

### CLOUD INFRASTRUCTURE

![EC2](https://img.shields.io/badge/EC2-COMPUTE-FF9900?style=for-the-badge&logo=amazonec2)
![DynamoDB](https://img.shields.io/badge/DynamoDB-DATABASE-4053D6?style=for-the-badge&logo=amazondynamodb)
![SNS](https://img.shields.io/badge/SNS-MESSAGING-E7157B?style=for-the-badge)
![IAM](https://img.shields.io/badge/IAM-SECURITY-DD344C?style=for-the-badge)
![CloudWatch](https://img.shields.io/badge/CloudWatch-MONITORING-9333EA?style=for-the-badge)

### APPLICATION LAYER

![Flask](https://img.shields.io/badge/Flask-BACKEND-111827?style=for-the-badge&logo=flask)
![Python](https://img.shields.io/badge/Python-LOGIC-3776AB?style=for-the-badge&logo=python)
![Nginx](https://img.shields.io/badge/Nginx-PROXY-009639?style=for-the-badge&logo=nginx)
![Gunicorn](https://img.shields.io/badge/Gunicorn-WSGI-499848?style=for-the-badge)
![DuckDNS](https://img.shields.io/badge/DuckDNS-DOMAIN-FACC15?style=for-the-badge)

</div>

## ◈ 05 — SYSTEM ARCHITECTURE

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD
    USER(["🎬 Movie Magic Users"])
    DNS["🌐 DuckDNS Domain"]

    USER --> DNS
    DNS --> NGINX

    subgraph AWS["☁ AWS CLOUD — SYDNEY"]
        subgraph EC2["Amazon EC2"]
            NGINX["Nginx Reverse Proxy"]
            GUNI["Gunicorn Server"]
            APP["Flask Application"]
            NGINX --> GUNI --> APP
        end

        DB[("DynamoDB")]
        SNS["Amazon SNS"]
        CW["CloudWatch"]
        IAM["IAM Role"]

        APP --> DB
        APP --> SNS
        EC2 --> CW
        IAM -. Secure Access .-> EC2
    end

    SNS --> EMAIL["📩 Email Notification"]

    style USER fill:#581c87,stroke:#e879f9,color:#fff
    style DNS fill:#164e63,stroke:#22d3ee,color:#fff
    style AWS fill:#020617,stroke:#a855f7,color:#fff
    style EC2 fill:#1e1b4b,stroke:#818cf8,color:#fff
    style APP fill:#831843,stroke:#f472b6,color:#fff
    style DB fill:#312e81,stroke:#818cf8,color:#fff
    style SNS fill:#831843,stroke:#ec4899,color:#fff
    style CW fill:#4c1d95,stroke:#c084fc,color:#fff
    style IAM fill:#7f1d1d,stroke:#f87171,color:#fff
```

## ◈ 06 — BOOKING JOURNEY

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    A["🔐 Login"] --> B["🎬 Discover"]
    B --> C["🕒 Showtime"]
    C --> D["💺 Seats"]
    D --> E["💳 Demo Checkout"]
    E --> F["🎟️ Confirm"]
    F --> G["📩 SNS"]
    F --> H["📱 QR Ticket"]

    style A fill:#4c1d95,stroke:#c084fc,color:#fff
    style D fill:#581c87,stroke:#e879f9,color:#fff
    style F fill:#831843,stroke:#f472b6,color:#fff
    style H fill:#164e63,stroke:#22d3ee,color:#fff
```

## ◈ 07 — CLOUD ENGINEERING

| Service | Responsibility |
| :--- | :--- |
| ⚡ Amazon EC2 | Linux application hosting |
| 💎 Amazon DynamoDB | NoSQL users and booking records |
| 📡 Amazon SNS | Booking email notifications |
| 🛡️ AWS IAM | Role-based cloud access |
| 📊 Amazon CloudWatch | Logs and monitoring |
| 🌐 Nginx | HTTP reverse proxy |
| ⚙️ Gunicorn | WSGI application server |
| 🔗 DuckDNS | Project-name domain resolution |

## ◈ 08 — PROJECT STRUCTURE

```text
MOVIEMAGIC/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── auth.html
│   ├── movie.html
│   ├── checkout.html
│   ├── bookings.html
│   └── admin.html
│
├── static/
│   └── UI assets and movie posters
│
└── aws/
    ├── iam-policy.json
    ├── nginx.conf
    ├── movie-magic.service
    └── cloudwatch-agent.json
```

## ◈ 09 — QUICK START

Clone your repository:

```bash
git clone https://github.com/rajeshdev86/MOVIEMAGIC.git
cd MOVIEMAGIC
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate on Linux:

```bash
source .venv/bin/activate
```

Activate on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies and launch:

```bash
pip install -r requirements.txt
python app.py
```

Visit `http://localhost:5000`.

Local execution uses SQLite for demonstration.

## ◈ 10 — AWS CONFIGURATION

```env
STORAGE=aws
TABLE=MOVIEMAGIC
AWS_DEFAULT_REGION=ap-southeast-2
SNS_TOPIC_ARN=YOUR_TOPIC_ARN
SECRET_KEY=YOUR_SECURE_SECRET_KEY
ADMIN_EMAIL=YOUR_ADMIN_EMAIL
HTTPS=0
```

Configure these variables securely on the EC2 server.

Never upload real environment secrets, access tokens or SSH private keys to GitHub.

## ◈ 11 — PROJECT GALLERY

> Add actual application screenshots to showcase the Movie Magic experience.

| Screen | Description |
| :--- | :--- |
| 🎬 Homepage | Cinematic movie discovery |
| 🔐 Authentication | Login and registration |
| 💺 Seat Selection | Interactive reservation |
| 🎟️ Digital Ticket | QR booking confirmation |
| ☁️ AWS Console | Cloud infrastructure |
| 📊 CloudWatch | Monitoring evidence |

## ◈ 12 — SECURITY BY DESIGN

- Password hashing
- CSRF protection
- IAM role-based access
- Transactional database operations
- Environment-based secrets
- Session authentication
- Reverse proxy architecture

HTTPS must be configured before collecting real user credentials.

## ◈ 13 — ENGINEERING OUTCOMES

- Full-stack cloud application development
- AWS infrastructure configuration
- NoSQL database integration
- Transactional booking architecture
- Linux server administration
- Application monitoring
- Cloud security fundamentals
- Public application deployment

## ◈ 14 — PROJECT SCOPE

Movie Magic is an educational AWS capstone application.

- Movie listings are demonstration data.
- Payments are simulated.
- SNS emails are sent to configured topic subscribers.
- Live availability depends on the EC2 instance and DNS configuration.

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:020617,50:581C87,100:020617&height=130&text=MEET%20THE%20DEVELOPER&fontSize=28&fontColor=FFFFFF"/>

### PASALA NEELIMA

**Cloud Computing | Python | Full Stack Development**

[![GitHub](https://img.shields.io/badge/CONNECT_ON_GITHUB-181717?style=for-the-badge&logo=github)](https://github.com/rajeshdev86)

![Profile](https://github-readme-stats.vercel.app/api?username=rajeshdev86&show_icons=true&theme=radical&hide_border=true&bg_color=0D1117)

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=18&duration=3000&pause=1000&color=E879F9&center=true&vCenter=true&width=650&lines=DESIGNED+FOR+THE+FUTURE;ENGINEERED+WITH+PASSION;POWERED+BY+AWS;THANK+YOU+FOR+VISITING"/>

### ⭐ DISCOVER. BOOK. EXPERIENCE.

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,50:7C3AED,100:EC4899&height=150&section=footer"/>

</div>
