# Contributing

Thanks for your interest in improving Dust Devil Offroad.

## Before making changes

1. Open an issue describing the bug or proposed improvement.
2. Keep changes focused. Avoid combining unrelated gameplay, rendering and UI changes in one pull request.
3. Preserve existing race rules unless a change explicitly targets them.
4. Avoid adding large dependencies for small features.

## Local development

This is currently a static HTML project. Run it through a local server:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Pull request checklist

- [ ] The game loads without console errors.
- [ ] Landing page and garage still work.
- [ ] A race can start, pause, resume and finish.
- [ ] Keyboard and touch controls still work where applicable.
- [ ] No unrelated race physics or scoring behavior changed.
- [ ] Performance has been checked on at least one lower-powered device.
- [ ] README or changelog is updated when behavior changes.

## Code style

- Prefer clear names and small, focused functions.
- Reuse existing Three.js geometries and materials where practical.
- Dispose of GPU resources only when they are no longer shared or needed.
- Avoid per-frame DOM updates unless the displayed value actually changes.
- Do not commit secrets, credentials, private keys or personal data.
