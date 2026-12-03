# APDA Committee Blog

A full-stack blog application for the APDA Tech Committee.

## Setup

### Prerequisites
- Node.js 22+
- npm

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd apdacommitteeblog
```

2. Install dependencies
```bash
# Frontend
cd frontend
npm install

# Backend
cd ../backend
npm install
```

### Development

Start both frontend and backend:

```bash
npm run dev

```



## Tech Stack

- Frontend: Vue 3 + TypeScript + Vite + TailwindCSS
- Backend: Node.js + Express + TypeScript + Prisma

## Post-quantum transport

The frontend NGINX container offers hybrid X25519MLKEM768 for HTTPS requests
to the API with classical compatibility. The Cloud Run ingress or any
external load balancer controls browser-facing TLS. Verify the public frontend,
API and any intermediary independently using the
[APDA verification procedure](https://github.com/APDA-Tech-Committee/.github/blob/main/security/post-quantum-migration.md).
[Google Cloud SSL policies](https://docs.cloud.google.com/load-balancing/docs/ssl-policies-concepts)
