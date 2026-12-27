# Virtual Life 3D · Goblin Awakening

[Play in your browser](https://kiragodmode.github.io/Virtual-Life-3D/)

Explore the city, visit Café Rose and hunt the Goblin King in Taman Mawar. The interface is in Indonesian. WebGL 2 gives you the 3D view. Browsers without WebGL use a simplified overhead map.

## First hunt

1. Choose Nadive or Ren, enter a character name and select **Main Online • Tamu** for co-op or **Main Solo** for offline play.
2. Tap **Taman Mawar** or press **J** to travel to the park.
3. Move with WASD or the joystick. Within five metres, tap **Serang** or press **J** to strike the nearest goblin.
4. Step out of range to recover. Defeated goblins return after 30 seconds.

## Alpha status

Solo play requires no account. City saves stay on your device. Solo hunt XP resets on reload.

Choose **Main Online • Tamu** to join without email. On your own device, **Lanjut Online • Tamu** reuses your saved guest session. Clearing site data or losing the session can permanently disconnect you from that character. Choose **Tamu sementara** on a shared device to keep the online session in the current tab only. The city save is still shared by the browser profile. For two players, use separate devices or one normal tab and one temporary guest tab.

Online play is experimental. The GitHub Pages return URL is configured. During this alpha, only project team members can receive email sign-in links through [Supabase’s built-in sender](https://supabase.com/docs/guides/auth/auth-smtp). The guest button is open to everyone. Signed-in players share their character name, avatar preset and position with other participants in the same world. Hunts share enemy health and save hunt XP separately from city XP. Traffic, missions and NPC conversations run locally.

## Running locally

Serve this directory with `python -m http.server 8000` and open [localhost](http://localhost:8000/). The bundled Three.js runtime is distributed under the MIT licence. The hosted co-op service is separate from the static files.
