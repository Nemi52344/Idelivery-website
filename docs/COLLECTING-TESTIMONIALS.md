# Collecting testimonials

For the "What riders say" section on the home page. The section is already
built — it appears as soon as there is something in the `TESTIMONIALS` list in
`assets/site.js`, and stays hidden while that list is empty.

Nothing goes on the site unless a real, named person said it and is happy to be
quoted. Not because of a rule, but because a visitor reading "Ramesh K, rider,
Coimbatore" believes Ramesh exists. If a customer or a journalist ever asks, the
answer has to be yes.

## Riders are the easy ones

604 EVs are on the road across five cities, and the service team speaks to these
riders every week. Five good quotes is an afternoon's work, not a project.

Ask at the moments riders are already talking to us: at a service visit, at
handover, or when a plan is renewed.

### What to ask

Open questions, because "was it good?" only ever gets "yes".

1. What were you riding before, and what changed when you switched?
2. Roughly how much are you saving a month on fuel?
3. Tell me about a time something went wrong — what did we do?
4. What would you say to another rider thinking about it?
5. How long have you been riding with us, and who do you deliver for?

The second and third questions produce the best quotes. Numbers are convincing,
and a story about something going *wrong* and being sorted is worth more than
any amount of praise.

### A message you can forward

> Hi [name], we're putting a few rider stories on the iDelivery website. Could
> you tell us in your own words what changed for you since you started riding
> with us — what you're saving, and how we've looked after you? Two or three
> lines is plenty, in Tamil, Hindi or English, whatever is easiest. If we use it
> we'd show your first name, your city and the app you ride for. Is that okay?

Ask in the language they are comfortable in and translate afterwards. Keep the
original message — that is the record of what they actually said and agreed to.

### What makes a usable quote

- Specific, not general. "I save about ₹4,000 a month on petrol" beats "very
  good service".
- Their words, lightly tidied. Fix grammar, never change the meaning, never add
  a claim they did not make.
- Two or three sentences. Longer gets skimmed.
- Consent in writing, saved. A WhatsApp "yes, you can use it" is enough.

## Business customers

Harder and slower, so start them now. The right person is whoever signs off the
fleet — operations or supply lead, not a buyer.

Ask after something has gone well: a peak handled, a city opened, a fleet
expanded. "Would you be happy to say a line about how the Diwali peak went?"
lands better than a cold request.

Their legal or comms team may need to approve the wording, which can take weeks.
Send them the exact sentence you want to publish, not a request to write one.

## Adding them to the site

`assets/site.js`, the `TESTIMONIALS` list near the top:

```js
const TESTIMONIALS = [
  {
    quote: 'exactly what they said',
    name:  'Full Name',
    role:  'Delivery rider, Coimbatore',   // or 'Head of Operations, Company'
    logo:  'zepto.svg',                    // optional; see the CLIENTS list
  },
];
```

Logos available in `img/clients/`: `india-post.png`, `dominos.svg`,
`instamart.svg`, `zepto.svg`, `blinkit.svg`, `zomato.svg`, `bigbasket.svg`,
`rapido.svg`.

For riders, leave `logo` out unless the platform has agreed to appear beside
that quote — a rider speaking for themselves is not the same as Zepto endorsing
us, and the logo makes it look like it is.

Keep the signed-off originals somewhere the team can find them, so anyone can
check later what was agreed.

## The four riders already photographed

`img/real/customers/handover-01…04.jpg` are real riders at collection, taken
around the same day. They are not used anywhere on the site now — the section
they were in was removed — but they are the obvious first four to approach,
because we already have the photograph.

**The registration is legible on the plate in each of the four shots.** Read it
off the image, look it up in the delivery or service records, and that gives the
rider the bike went to and a number to call. The numbers run close together, so
it looks like one batch on one day, which should make the lookup quick.

Deliberately not written down here: this repository is public, and a vehicle
registration plus a photograph identifies a specific person. Take the numbers
from the images when you need them and keep them in your own records.

That turns this from "go and find some riders" into four phone calls. Each one
can supply the quote and the consent for the photograph we already hold, in the
same conversation. Once you have both, add `photo:` alongside the quote in
`TESTIMONIALS` and that rider appears with their own face.

One thing to settle before publishing these particular photographs: the plate is
readable in all four. On a 46px avatar it is invisible, but if any of them is
ever used at a larger size, decide whether it should be blurred first.

## Status, 2 December 2026

The four names are on the site: Mughileshwaran (Coimbatore), Nandhakumar
(Chennai), Rajashekar (Bengaluru) and Kavin S (Coimbatore), each with the face
crop from their handover photograph.

**The wording is still ours, not theirs.** The quotes were written here as
stand-ins and the names were added afterwards, so no rider has yet said these
sentences or agreed to the photograph. Two things close that gap, and they can
happen in one phone call each: read the rider the line that sits under their
name and ask whether it is true for them, changing it to their own words where
it is not; and ask whether the photograph can be used. Save the reply. The
forwardable message above is written for exactly this.

Until then the section is accurate in substance - the numbers are real - but it
puts words in named people's mouths, which is the one thing this file was
written to prevent.
