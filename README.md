# Iron Gym

![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?logo=tailwind-css&logoColor=white)

Landing page de academia, em tema escuro, com animações e rolagem suave.

**[Ver no ar](https://lp-iron-gym.vercel.app)**

## O que tem na página

- Hero, diferenciais, aulas, planos, depoimentos e chamada final
- Botão flutuante de WhatsApp
- Animações com Framer Motion e rolagem suave com Lenis

## Tecnologias

React 19, Vite 7, Tailwind CSS 3, Framer Motion, Lenis e Lucide React.

## Como rodar

Requer Node.js 20.19 ou superior.

```bash
git clone https://github.com/alessandrolsdev/lp-iron-gym.git
cd lp-iron-gym
npm install
npm run dev
```

O site abre em `http://localhost:5173`.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção em `dist/` |
| `npm run preview` | Serve o build localmente |
| `npm run lint` | ESLint |

## Estrutura

```text
src/
├── components/   # Peças reutilizáveis: botões, cards, animações
├── layout/       # Navbar, CTA e Footer
├── sections/     # Hero, Features, Classes, Pricing e Testimonials
├── App.jsx
└── main.jsx
```

## Licença

Copyright © 2026 Nexus Eleva. Código proprietário: não pode ser copiado, modificado ou distribuído sem autorização. Veja [LICENSE](LICENSE).
