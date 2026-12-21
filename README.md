# Hortan · Multiplayer strategy game

**Role** · Full-Stack Game Developer  
**Stack** · TypeScript, React, Node.js, Express, WebSocket, Vite  
**Demo** · [Play Hortan](https://dev.paultitov.com/)

```mermaid
flowchart LR
    A["Browser / Telegram Mini App"] -->|"Join or send action"| B["Room transport"]
    B --> C["Room engine"]
    C -->|"Player-specific state"| B
    B -->|"WebSocket update"| A
```

## Code sample · Room invitations

The invitation parser accepts a six-digit room code from a lobby URL. The room join request is a separate step. This excerpt is formatted from the project source.

```ts
export function readRoomInviteCode(href: string): string | null {
  try {
    const url = new URL(href);
    if (url.pathname !== '/' || url.searchParams.has('game') || url.searchParams.has('g')) {
      return null;
    }

    const code = url.searchParams.get('room');
    return code && /^\d{6}$/.test(code) ? code : null;
  } catch {
    return null;
  }
}
```

The room engine serializes and restores state and produces player-specific views. The Telegram adapter responds to theme and viewport changes.

## Upwork portfolio copy

**Title** · Hortan | Multiplayer Strategy Game & Telegram Mini App

**Role** · Full-Stack Game Developer

**Description**  
I built Hortan, a hex-based strategy game for browsers and Telegram Mini Apps. Players can create private rooms, invite friends with a six-digit code, or play solo. I implemented the interactive board, multiplayer room handling, WebSocket updates, and the Telegram integration. The app supports touchscreens and English, Ukrainian, and Russian.

**Skills** · TypeScript · React · Node.js · Web Development · Game Development
