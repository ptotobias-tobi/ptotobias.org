# Tobias PTO site instructions

This is a static site with no build step. Keep changes simple, accessible, and visually consistent with `index.html`.

## Adding or updating events

Edit `events.js` only. Add an object inside `window.TOBIAS_PTO_EVENTS` using this shape:

```js
{
  title: "Family Bingo Night",
  startDate: "2027-02-12",
  endDate: "2027-02-13", // Optional; omit for a one-day event.
  time: "6:00–7:30 p.m.", // Optional.
  location: "Tobias Elementary Gym", // Optional.
  description: "Join us for an evening of bingo and family fun.", // Optional.
  url: "https://example.com/register", // Optional.
  linkLabel: "Register" // Optional; defaults to “Event details”.
},
```

- Dates must use `YYYY-MM-DD` so they behave consistently in every browser.
- Do not manually remove an event just because it has passed. The page keeps recently held events visible, then automatically hides each one one calendar month after its end date.
- If no events are in range, the Events navigation link and the entire Events section hide automatically.
- Keep event text concise. Use the event URL for lengthy details or registration forms.
- Open `index.html` in a browser and confirm the event content and layout before committing.
