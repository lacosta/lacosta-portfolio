# lacosta.dev

**Frontend Developer · React & TypeScript**

My personal portfolio: the independent products I'm building, my professional experience, and how I approach complex production frontend applications.

### [Visit the live portfolio →](https://www.lacosta.dev/)

## About me

I specialize in React and TypeScript, working on enterprise and financial applications where interfaces and business logic can get complex. My focus is on reusable components, design systems, and API integrations that make those interfaces easier to use and maintain.

I care about accessibility, frontend performance, and maintainable, well-tested code—not just getting a feature out the door.

## Featured projects

Four independent products, ranging from developer tools and interactive learning experiences to personal finance and creative commerce platforms.

| Mockadabra                                                                                                                                                | Caelo                                                                                                                                                 | Ani Studio                                                                                                       | GitLands                                                                                                              |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| ![Mockadabra project artwork with API request and response panels](public/projects/mockadabra/cover.webp)                                                 | ![Caelo financial dashboard showing accounts, budgets and financial assistant](public/projects/caelo-finance/cover.webp)                              | ![Ani Studio embroidery website showcasing a personalized handmade piece](public/projects/ani-studio/cover.webp) | ![GitLands project artwork with low-poly islands, a commit graph and a terminal](public/projects/gitlands/cover.webp) |
| A Chrome extension for mocking and modifying API requests, with rules, projects, environments, variables, and advanced request matching.                  | A personal finance platform for managing accounts, transactions, budgets, debts, savings goals and analytics, with an AI-powered financial assistant. | A creative commerce website showcasing handmade embroidery, finished pieces and personalized commissions.        | A 3D adventure game that teaches Git through real incidents, a simulated terminal and a live commit graph.            |
| **Published on the Chrome Web Store**                                                                                                                     | **Live · Restricted access**                                                                                                                          | **Live · Public**                                                                                                | **Playable · Open source**                                                                                            |
| [Website](https://mockadabra.com/) · [Add to Chrome](https://chromewebstore.google.com/detail/mockadabra-api-mocking-re/adgcjoalakjmjofmkjgfgpakmnecdigb) | [Live application](https://caelo-mu.vercel.app/login) · Limited access                                                                                | [Visit website](https://anistudio.store/)                                                                        | [Play it](https://gitlands-adventure.vercel.app/)                                                                     |

## Inside the portfolio

- Interactive project showcase using the **View Transitions API**, with a fallback for unsupported browsers.
- A **Git graph-inspired timeline** of my professional experience.
- Responsive layouts with light and dark themes.
- Accessible interactions and subtle animations that respect reduced-motion preferences.
- A contact form integrated with **Resend**.

## Tech stack

- **Foundation:** Next.js 16 (App Router), React 19, TypeScript.
- **Presentation:** Sass / SCSS, Next Font, Lucide React.
- **Integrations:** Resend, Vercel Analytics.

## Running locally

You'll need **Node.js 20.9+** and **pnpm**.

```bash
pnpm install
pnpm dev
```

Open [localhost:3000](http://localhost:3000).

To enable contact-form email delivery, optionally create `.env.local`:

```env
RESEND_API_KEY=re_your_key_here
CONTACT_FROM_EMAIL="Website contact <onboarding@resend.dev>"
```

Keep this file private. Use a sender on a Resend-verified domain for production email.

## Contact

[Portfolio](https://www.lacosta.dev/) · [GitHub](https://github.com/lacosta) · [LinkedIn](https://www.linkedin.com/in/lacostadev/)
