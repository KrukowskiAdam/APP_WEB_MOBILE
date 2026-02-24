# APP_WEB_MOBILE – komendy

Krótko: to jest template aplikacji web + mobile.

## Frameworki / technologie

- React
- TypeScript
- Vite
- Tailwind CSS
- Capacitor (iOS/Android)
- framer-motion
- ionicons

## Development (localhost)

```bash
npm run dev
```

## Build produkcyjny (web)

```bash
npm run build
```

## Podgląd builda lokalnie

```bash
npm run preview
```

## Capacitor – podstawowe

```bash
npm run cap:add:ios
npm run cap:add:android
npm run cap:sync
npm run cap:sync:ios
npm run cap:sync:android
```

## Skróty mobile (build + sync)

```bash
npm run mobile:sync
npm run mobile:sync:ios
npm run mobile:sync:android
```

## Typowy flow

1. Kodujesz lokalnie:

```bash
npm run dev
```

2. Synchronizacja pod mobile:

```bash
npm run mobile:sync
```

3. Otwieranie projektów natywnych:

```bash
npx cap open ios
npx cap open android
```
