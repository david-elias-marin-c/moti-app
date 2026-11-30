<div align="center">

# Moti

**Book a haircut in seconds. Run your chair without the back-and-forth.**

A scheduling app that connects barbers and clients, built with Next.js and Tailwind CSS.

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![Next.js](https://img.shields.io/badge/Next.js-black?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Working with AI Agents](#working-with-ai-agents)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## About

Moti is a web app that makes scheduling haircuts simple for both sides of the chair. Clients can see a barber's availability and book an appointment. Barbers can manage their schedule without juggling DMs, calls, and text messages.

The project started as part of the **Three Days Challenge of Coding Agents** by **Lab10 AI** (began November 18, 2026), where the goal is to build a real product by working alongside an AI coding agent, in this case **OpenAI Codex**.

> **Status:** Moti is under active development. Features and structure will change quickly.

## Features

**Planned for the MVP**

- [ ] Barber profile with services and pricing
- [ ] Availability and working hours management
- [ ] Client booking flow (choose service, date, and time)
- [ ] Appointment confirmation
- [ ] Reschedule and cancel appointments
- [ ] Barber dashboard with upcoming appointments
- [ ] Responsive, mobile-first UI

**Later**

- [ ] Email / SMS reminders
- [ ] Authentication for clients and barbers
- [ ] Multi-barber / shop support
- [ ] Payments and deposits

## Tech Stack

| Layer      | Technology                                      |
| ---------- | ----------------------------------------------- |
| Framework  | [Next.js](https://nextjs.org/)                  |
| Styling    | [Tailwind CSS](https://tailwindcss.com/)        |
| Language   | TypeScript                                      |
| AI Tooling | [OpenAI Codex](https://openai.com/) coding agent |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18.18 or later
- npm, pnpm, or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/moti.git
cd moti

# Install dependencies
npm install
```

### Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Other scripts

```bash
npm run build   # Create a production build
npm run start   # Run the production build
npm run lint    # Lint the codebase
```

## Project Structure

```text
moti/
├── AGENTS.md        # Instructions and conventions for coding agents
├── app/             # Next.js routes and layouts
├── components/      # Reusable UI components
├── public/          # Static assets
└── ...
```

> Update this tree to match your actual folders as the project grows.

## Working with AI Agents

This repo is built with a coding agent in the loop. [`AGENTS.md`](./AGENTS.md) documents the project's conventions, commands, and guidelines so any agent (or human contributor) can work consistently in the codebase.

If you are using an AI agent on this repo, read `AGENTS.md` first.

## Roadmap

- [x] Project setup with Next.js and Tailwind CSS
- [x] Agent instructions in `AGENTS.md`
- [ ] Core booking flow
- [ ] Barber availability management
- [ ] Appointment management (reschedule / cancel)
- [ ] Database and persistence
- [ ] Authentication
- [ ] Deployment

## Contributing

Contributions, ideas, and feedback are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to your branch: `git push origin feat/your-feature`
5. Open a Pull Request

Please follow the conventions in `AGENTS.md`.

## License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for details.

## Author

**<Your Name>**
[GitHub](https://github.com/<your-username>) · [LinkedIn](https://linkedin.com/in/<your-handle>)

Built during the Three Days Challenge of Coding Agents with [Lab10 AI](https://lab10.ai).
