<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project structure

- Sample content (testimonials, company details) lives in `src/data/`; pages read from there, never hardcode it. Products come from the backend API via `useProducts()` (`src/hooks/use-products.ts`); `src/data/products.ts` is only the bundled photos plus an offline/first-paint fallback.
- All HTTP calls go through `src/lib/api.ts` (validated with Zod). Never put secrets in frontend code: only the public `VITE_API_URL` is configured.
- The Express + PostgreSQL backend lives in `backend/` (own package.json). See the root README.md.
- Cart maths lives as pure functions in `src/lib/cart.ts`, with state in `src/context/CartContext.tsx` (browser storage only). The server recalculates every price at checkout; the cart total shown is an estimate.
- Components are grouped as `components/layout` (nav, footer), `components/shared` (reused across pages) and `components/home` (homepage sections).
