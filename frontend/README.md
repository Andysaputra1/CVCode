# Mushroom Vision Frontend

The React and Vite interface for Mushroom Vision. Users can upload a mushroom photo, request a prediction from the Flask API, and view the predicted class, confidence score, and descriptive metadata.

This folder is part of the main CVCode repository. See the [project README](../README.md) for backend setup, model files, API documentation, and complete local development instructions.

## Development

From this folder:

```bash
npm ci
npm run dev
```

Use the URL printed by Vite. To connect to a local backend, set `API_URL` in `src/components/Scanner/Scanner.tsx` to `http://localhost:5000`. The checked-in value points to the previously configured Railway service.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint for the configured JavaScript and JSX files |

The interface includes TSX components, but there is no separate TypeScript type-checking command in this project. Interface text is currently in Indonesian.
