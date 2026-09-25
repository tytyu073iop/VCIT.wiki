All source is in the repo root (no `src/` tree).

| File                         | Purpose                                                          |
| ---------------------------- | ---------------------------------------------------------------- |
| `main.ts`                    | Express entrypoint. Defines routes and starts the server.        |
| `renderSite.ts`              | `AiChat` wrapper around `@openrouter/sdk`.                       |
| `SiteLifeCycle.ts`           | Coordinates site creation, readiness, and content retrieval.     |
| `SiteRepositoryInterface.ts` | `SiteRepository` interface (`add`, `getMutating`).               |
| `SiteRepositoryImpl.ts`      | In-memory `Map` implementation of `SiteRepository`.              |
| `Site.ts`                    | Domain object holding a site's content and readiness state.      |
| `secretsAdapter.ts`          | Reads `OPENROUTER_API_KEY` from the environment.                 |
| `pollingPage.ts`             | Returns the HTML polling page that waits for a site to be ready. |
| `texts.ts`                   | Centralized copy and the prompt template sent to the model.      |

