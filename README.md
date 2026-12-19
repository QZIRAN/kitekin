# Kitekin

[Play in a browser](https://qziran.github.io/kitekin/) or open index.html locally. The game source and all assets are inside that file. No build step is required.

Two paper kites, one musical string. Solve 15 sky puzzles solo or write a duet with a friend online.

## Catch the stars
Lift and tilt the string until every gold star lights up. Steer clear of spiky shadows. Pluck the string to play the chord. In the second sky, a ring bends your line. In the third, its reflection plays too.

Your final kite positions become notes. Finish all 15 puzzles and choose **Hear your song** to listen to the melody you made. Try a different shape when you fly again.

## Controls
- Tap a rail or drag a kite. Use W/S for the left kite and ↑/↓ for the right.
- Press Space or choose Pluck. The game counts each step between positions, even when dragging. There’s no timer.
- M toggles sound. Choose ? to reduce motion. Solo play works offline once loaded.
- Text updates for screen readers describe both kites and whether the string is too high or low. Row 1 is at the top, row 5 at the bottom.

## Online duet
Choose **Fly together**. One player hosts and shares the room code privately. The other opens the same game, enters the code and chooses Join.

The host steers the left kite. The guest steers the right. Either key pair moves your own kite online. Tap your partner’s rail to suggest a position. When the stars light up, both players pluck. The first note holds until the second arrives. Moving a kite releases the held note.

Keep both tabs open. If the connection drops, the host should choose Reconnect first, then the guest. If your partner leaves, choose Continue solo to finish your song from the last synced chord. Refreshing or closing a tab loses the progress on that device.

**Privacy** — Play only with someone you trust. Online play uses PeerJS Cloud and WebRTC with Google STUN and PeerJS relay servers. Your peer may see your IP address. Connection services receive network details. The game exchanges random identifiers, position cues, moves and progress. There is no matchmaking, chat, microphone or camera access. Some networks may prevent a connection.

## How it was made
Created for AI Browser Game Jam 6 around SHAPE UP. Changing the shape of the string changes the notes you can reach.

OpenAI Codex generated the design, game code, text, level patterns, Canvas illustrations and Web Audio synthesis. A solver checked all 25 kite positions in each puzzle and caught an unreachable star in the final sky. The star was moved and all 15 puzzles were tested again. The cover uses the game’s own drawing code. No AI service runs during play.

Networking uses [PeerJS 1.5.5](https://peerjs.com/) under the MIT license, included in the game. Browser automation tests used Playwright and Chrome.

The Kitekin source is available under the MIT license. See LICENSE. The bundled PeerJS release retains its own MIT notice inside index.html.
