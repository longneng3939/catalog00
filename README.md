

# Nuxt + Supabase Starter

This project ships with the Nuxt Supabase module pre-installed. Look at the [Nuxt documentation](https://nuxt.com/docs/getting-started/introduction) and the [Supabase module guide](https://nuxt.com/modules/supabase) to learn more.

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Environment Variables

Create a `.env` file in the project root with your Supabase project credentials:

```
SUPABASE_URL=your-supabase-url
SUPABASE_KEY=your-public-anon-key
```

The Nuxt Supabase module automatically reads these variables on both client and server.

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.
