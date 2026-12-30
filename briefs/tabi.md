# Brief: Tabi (planificador de viajes a Japón, en español)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the goal and the scope change. The app is in Spanish: write `report.md` and the
issue titles of `findings.json` in Spanish.

## Scope

- This phone is a test device with no real accounts. **Do not tap "Entrar con Google"**:
  sign-in is out of scope. Everything below works without an account.
- Out of scope, do not report: the Google sign-in, the "REPASAR CON IA" button being
  disabled (it needs an account), and the small "RETORNO:" debug line at the bottom of
  the first screen.
- The map has no API key in this test build. If a map is blank, grey or closes the app,
  note it ONCE as "known: no map key in the test build" (severity cosmetic) and do not
  go back to map screens.
- The app talks to the production catalogue. Only read it; there is nothing to pay or send.

## Your goal, as your persona

On the first screen tap **"Crear mi viaje a Japón"** and go through the whole flow:

1. **Días** and **ritmo**: pick the number of days your persona wants (see your `goal`).
2. **Ciudades**: swipe the cards (right = I want it, left = no). Accept at least 4 cities.
3. **Gustos**: tick a few, or continue without any.
4. **Lugares**, city by city: swipe places and dishes. Check that every card has a photo
   that looks like the place or dish named, a readable title and a readable description.
5. **Borrador** (the draft itinerary): this is the most important screen. Check:
   - Does it say clearly what you will see each day and in which city?
   - If it says days are missing ("PARA VERLO TODO NECESITAS N DÍAS", "FALTAN N LUGARES"),
     is it clear what to do? Try the "Alargar el viaje" button.
   - Tap a stop: move it to another day, then remove another one ("QUITAR DEL VIAJE").
   - If there is a "NO CABEN" list, add one of its places to a day.
   - Use **DESHACER**, then open **HISTORIAL** and undo one single change from the list.
     Check that the other changes are still applied.
6. Save the draft. Check that it appears on the first screen as "TU BORRADOR", open it,
   look at the day-by-day plan, and use **REPLANIFICAR** to go back to the draft screen,
   change one thing, save again, and leave with "← VIAJE".
7. With the actions you have left, open **"Ver demo"** from the first screen and look at
   the trip screens (plan, a place sheet).

## Also look at

- Cards with no photo, a broken photo, or a photo that clearly is not the place or dish:
  give the exact name on the card.
- Text cut off or overlapping at your font size, buttons under the system navigation bar.
- Whether the swipe gesture is discoverable and whether there is a way to go back a step.
- Wording a first-time traveller to Japan would not understand.
- What happens with extreme choices: the fewest days with many cities, or rejecting
  every city.
