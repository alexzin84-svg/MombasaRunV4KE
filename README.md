# MombasaRunV4KE
Build mobile game "Mombasa Road Run" for Android.  Endless runner, tap screen to jump.  Obstacles: red matatu, black pothole.  Crash shows popup "UmeGonga!" with button "Watch Ad to Revive". Score top left = meters.  Kenyan theme: background Nairobi highway, add hooting sound. Export as PWA so it works offline.
# Mombasa Road Run

An endless runner mobile game with a Kenyan theme, built with React Native and Expo.

## Features

- **Tap to Jump**: Simple one-finger gameplay - tap anywhere on the screen to jump
- **Obstacles**: Navigate past red matatus (buses) and potholes
- **Progressive Difficulty**: Speed increases as you score more meters
- **Kenyan Theme**: Nairobi highway scenery with authentic sound effects
- **Offline Support**: Works as a PWA (Progressive Web App) for offline play
- **Ad Revival**: Watch ads to continue playing after crashing
- **Score Tracking**: See your distance in meters at the top left

## Game Mechanics

1. Start the game from the main menu
2. Tap to make the player jump
3. Avoid obstacles coming from the right
4. The speed increases every 100 meters scored
5. When you crash, you see "UmeGonga!" (You've crashed!)
6. Choose to watch ads to revive or return to menu

## Controls

- **Tap Screen**: Jump
- **Main Menu**: Exit to home screen after crash

## Technologies Used

- **React Native**: Cross-platform mobile development
- **Expo**: React Native framework with web support
- **TypeScript**: Type-safe development
- **PWA**: Service Worker for offline functionality
- **Web Audio API**: Dynamic sound generation

## Building & Deployment

### Local Development
```bash
npm install
npm run dev
```

### Build for Web (PWA)
```bash
npm run build:web
```

The output will be in the `dist` folder, ready to deploy to any static hosting service.

### Deploy as PWA

1. The `public/manifest.json` defines the app metadata
2. The `public/sw.js` enables offline caching
3. Host the `dist` folder on any web server
4. Users can "Install" the app to their home screen

## Game Features

- Nairobi highway background with road markings
- Emoji-based graphics (player, obstacles)
- Dynamic sound effects (hooting on start, crash sound)
- Smooth physics and collision detection
- Responsive design for all screen sizes

## Scoring

- Score is measured in meters
- You gain 1 meter per 0.1 seconds of gameplay
- Obstacles spawn every 1.2 seconds
- Speed increases: base 8px/frame + 0.5px per 100 meters

## Customization

Edit `components/MombasaGame.tsx` to modify:
- Game difficulty (obstacle frequency, speeds)
- Player/obstacle appearance
- Sound effects
- Colors and styling

Edit `components/GameStartScreen.tsx` for menu customization.

Edit `components/GameOverScreen.tsx` for crash screen customization.

## Notes

- The game works best on mobile devices or responsive browser windows
- Service Worker caching improves performance on repeat visits
- Audio context requires user interaction to play sounds (browser security)
- Collision detection uses simple bounding box algorithm

Enjoy Mombasa Road Run!
