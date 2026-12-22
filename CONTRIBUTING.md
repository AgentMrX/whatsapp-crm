# Using this project

1. Make your own copy on GitHub.
2. Set it up with the [guide](https://mrraoai.com/resources/whatsapp-crm-free-wacrm-setup-guide).
3. Change the name, logo and features to suit your business.

## Report a bug

Use the [bug report](https://github.com/AgentMrX/whatsapp-crm/issues/new?template=bug_report.yml) form. Include the
commit, where you host it and the logs, with all keys removed.

For security issues, follow [SECURITY.md](./.github/SECURITY.md) and do not open a public issue.

## Dev-loop reference

The scripts you will use:

| Command | What it does |
| --- | --- |
| `npm run dev` | Turbopack dev server on port 3000. |
| `npm run build` | Production build. Next also runs its own typecheck here. |
| `npm run typecheck` | `tsc --noEmit`. Fast TS-only pass. |
| `npm run lint` | ESLint. |
| `npm run format` | Prettier write. |
| `npm run format:check` | Prettier in check-only mode. Useful in CI. |

## License

MIT. Keep the [`LICENSE`](./LICENSE) file in your copy.
