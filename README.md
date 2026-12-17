# Airport Authority (Kestrel Field)

A top-down airport management game in the style of Sim Airport and Airport CEO. It runs in the browser as a single file with no build step and no dependencies.

## Play

Open `index.html` in a browser. If you turn on GitHub Pages for this repo (Settings → Pages → deploy from `main`, root folder), you can play it at `https://annabxclu.github.io/Airport-Authority/`.

Choose **Starter airport** for a working terminal, or **Empty airfield** to build from scratch.

## What's in it

- **Terminal building:** paint floor, walls and the secure zone across three levels, joined by stairs, escalators and elevators.
- **Departing passengers:** entrance doors → check-in with bag drop → security (x-ray belt with trays, scanner arch, random pat-downs) → shops, food, tables and restrooms → gate seating → boarding pass check → jet bridge.
- **Arriving passengers:** jet bridge → baggage claim carousel (each person picks up their own bag) → out the doors.
- **Airside:** small, medium and large stands with jet bridges. Planes land, taxi, park and get visits from a fuel truck and a baggage cart, then push back with a tug, hold short and take off. Only one plane uses the runway at a time.
- **Airline:** six aircraft types, 16 routes and a daily timetable with a 24-hour chart for each plane. The timetable checks for clashes and has a "next free slot" helper.
- **Build your own stores:** paint a store area, add a register, shelves, display cases, drinks fridges and coffee stations, then pick what each fixture sells from 20 products, set prices and restock. Passengers browse, pick items up and pay at the register.
- **Baggage system:** lay conveyor belts from check-in through a bag scanner to bag makeup, and from a bag unload chute to a carousel. Bad routing gets bags stuck, misrouted or fined.
- **Staff:** hire check-in agents, security officers, gate agents, baggage handlers and janitors on early, late and night shifts. They walk to their posts, and unstaffed desks close.
- **Partner airlines:** sign contracts so other airlines fly from your gates and pay landing and passenger fees.
- **Running the airport:** a departures and arrivals board, passenger moods and a star rating, daily profit and loss, loans, and a day/night cycle with runway lighting.

## Controls

- Drag to move the map. Pinch or scroll to zoom.
- Tap anything to inspect it.
- With a build tool selected, drag to paint. To place an object, tap to preview it, then tap again (or press **Place**) to build. Use two fingers to move the map while a tool is selected.
- Desktop: click to place, right-drag to move the map, Space pauses, arrow keys move the map.

Your progress saves in your browser's local storage.
