OPEN CITY DRIVE:https://vatsalvarma.github.io/V-GAME-1.1.1/
---
<img width="1917" height="867" alt="Screenshot 2026-12-07 150414" src="https://github.com/user-attachments/assets/6d8ce97e-ef43-42ae-b92b-8c61813fd352" />
---
<img width="1917" height="867" alt="Screenshot 2026-12-07 141829" src="https://github.com/user-attachments/assets/5f0b2022-d82b-42d9-a9a6-71cd13b93291" />
---
<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/b10528f4-845d-45f7-84d3-58c71398271a" />
---
<img width="1917" height="865" alt="Screenshot 2026-12-07 140946" src="https://github.com/user-attachments/assets/340bded9-7ed2-4ddc-a903-075dd007ee0c" />
---
<img width="1917" height="870" alt="Screenshot 2026-12-07 134848" src="https://github.com/user-attachments/assets/bc380e08-cfa4-425e-b4eb-d90d30bce954" />
---




FOLDER:  index.html + car.glb (BMW) + your map.glb (+ car2.glb ... car12.glb for more cars)

CAR NOT ON THE TRACK / FALLING?
  1) Click "Place car on map": fly with W/A/S/D, Q/E down/up, Shift fast, wheel = speed, drag = look.
     A RED MARKER must be visible (= ground found). Fly low over the road, press ENTER.
     Then paste the printed  spawn: { x, y, z, yaw }  line into CONFIG.map in index.html (~line 73).
  2) If the car still falls: the game only treats map parts as ground if they are NOT matched by
     CONFIG.map.ignoreCollision (trees, leaves, bushes, clouds, sky, wires). Check your ground/road
     part names are not matched there. If the map is huge/slow, you can set collisions: false (flat map only).
  3) Safety: if the car drops 25 m below the last ground it touched it is put back automatically (R = reset).

WHERE TO CHANGE NAMES (open index.html, find CONFIG, ~line 73)
  CONFIG.map.files    map file name(s), e.g. ['my-track.glb']
  CONFIG.map.scale    map too small -> 10 / 100 ; too big -> 0.1 / 0.01
  CONFIG.map.spawn    null = automatic, or { x, y, z, yaw }
  CONFIG.cars         one line per car: { name: 'My Car', file: 'my-car.glb' }  (yaw: 180 if it drives backwards)

DOUBLE-CLICKING index.html: browser blocks reading map.glb/car.glb -> use the buttons
  "Choose map .glb" / "Add car .glb", or run  python -m http.server  and open http://localhost:8000
GitHub Pages: upload all files to repo root (each file under 100 MB).

CONTROLS: W/S gas+brake, A/D steer, Space handbrake, Shift boost, C camera, L lights, V paint,
N day/night, T rain, R reset car, Tab = garage, F = flip car direction


UPDATE
- Car facing backwards (front wheels at the back)? It is auto-detected from the tail lights; if still wrong press F or click "Flip car direction" in the garage. The choice is remembered per car.
- Falling through the map: ground detection now reaches further, ignores flicker (0.3 s grace), and respawns you at the last good ground if you do fall.
- If it STILL falls on one spot, tell me the part name there, or edit CONFIG.map.ignoreCollision.
