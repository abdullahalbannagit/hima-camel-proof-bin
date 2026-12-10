# Hima – Camel-Proof Camp Bin Kit: Build Plan

Team M4 · Tatweer Hackathon Edition 2 · Track 1: Environment

## Summary

Hima (حِمى) is a kit that makes an ordinary campsite bin camel-proof, wind-proof and sand-proof, with no electronics. It has three parts: a 3D-printed lock that a camel's lips cannot open, an elastic band that stops bags blowing out, and four screw-in sand pegs with straps that keep the bin standing. Only the lock is printed. Everything else is bought.

We build it as a retrofit kit, not a whole bin, because our printer cannot print a full bin. A kit also fits the bins municipalities already place at campsites. Testing happens at the Liwa International Festival camps and the Al Dhafra Festival, both running during the build phase.

## The problem

About one in 100 camel deaths in the UAE is caused by eating plastic left by campers and litterers ([The National](https://www.thenationalnews.com/uae/environment/uae-recycling-hundreds-of-uae-camels-have-died-from-eating-plastic-bags-study-shows-1.1117788)). The masses found in their stomachs hold plastic bags, rope and bottle parts, including caps.

- **Bins alone don't stop it.** The researcher behind the study says bags are often blown across the desert by wind even when people bin them properly. Open bins also let camels pull rubbish out.
- **The plastic ban doesn't solve it.** The UAE's 2026 ban covers thin single-use bags, cups, cutlery and plates, but exempts refuse bags ([Arabian Business](https://www.arabianbusiness.com/culture-society/uae-to-ban-wider-range-of-single-use-plastic-products-from-january-1-2026)). Bottles and rope are not covered.
- **Al Dhafra is camel country.** The region has 122,977 camels ([Gulf News](https://gulfnews.com/uae/how-abu-dhabi-nurtures-camels-a-thriving-heritage-1.103234048)), and winter desert camping is a weekend habit for many families ([The National](https://www.thenationalnews.com/uae/messy-campers-risk-uae-s-wildlife-with-litter-experts-warn-1.955997)).

## Design goals

The kit is designed to beat four things: camel lips, wind, sand and sun.

| Threat | How the design handles it |
| --- | --- |
| Camel lips | Opening needs two moves in order: press a small button at the bottom of a finger-sized well, then slide the handle back. Pulling the handle first locks the button harder. Lips can grab and pull, but can't do both. |
| Wind | The lock holds the lid shut, and an elastic band holds the bag over the rim so it can't lift out. |
| Sand | Wide clearances and drain slots in the lock, so grains fall through instead of jamming it. |
| Sun and heat | Printed in heat-resistant filament (PETG or ASA, not PLA). |
| Tipping | Four screw-in sand pegs, one at each corner, strapped to tie rings on the bin. |

PLA softens at around 60 °C, which a dark surface in the desert sun or a parked car can reach. PETG handles more heat; ASA also resists UV but usually needs an enclosed printer.

## Sand clearing: passive design instead of motors

We will not use motors. Sand jams gears and wears out seals, and a motor needs a battery and solar panel that desert heat degrades.

The design clears sand without power:

- **Sand-escape slots** in the lock housing, its guard rail and the button well, so grains fall through instead of packing.
- **Wide gaps:** 0.6 mm per side and 1.2 mm on top around the bolt, larger than most dune grains (0.125 to 0.35 mm).
- **Few moving parts:** one bolt with its spring printed in, and the bin's own hinge.

We dropped the domed lid cap from the first plan. It was one more large part to print by 15 December, and most bin lids already slope a little. Sand that settles on the lid is brushed off by hand.

## What we build

The kit fits one standard bin we buy for the demo. We design every part to its measurements and buy two bins: one gets the kit, one stays normal as the comparison.

| Part | What it does | Made from |
| --- | --- | --- |
| Press-and-slide lock | Keeps the lid shut against lips, wind and tugging | **Printed** PETG: housing, bolt (spring printed in, no metal spring) and keeper; M4 screws |
| Elastic bag band | Holds the bag over the rim so wind can't lift it out | Bought elastic band or bungee loop |
| Sand pegs, straps, tie rings | Hold the bin upright in wind and when pushed | Bought: 4 screw-in 40 cm sand pegs, 4 straps or steel cables (no rope: rope is found in dead camels' stomachs), 4 tie rings |
| Instruction sticker | How to open and lock, and what to do when the bin is full | Printed at a copy shop on weatherproof vinyl, Arabic first, English underneath |

There is no hook or rack for full bags. A full bag hung or left outside the bin is what a camel can reach and tear open, so the sticker says: "Full? Tie the bag and take it to your car or the collection point."

**Print settings (starting point):** PETG, 0.2 mm layers, at least 4 walls, 100% infill on the bolt and keeper, 40% on the housing. Print the lock so pulling forces run along the layers, not across them.

## Tests and evidence

We measure each of these and publish the results in this repository.

1. **Wind test.** Leaf blower at both bins, stepping up the speed. Record the wind speed (km/h) at which each item (bag, bottle, wrapper) leaves each bin.
2. **Force test.** Using a luggage scale, measure the force (kg) needed to pull the lid open and to tip the bin over, for the normal bin and the Hima bin. Pull up on the front corner of the lid furthest from the lock too: a plastic lid flexes, and lips must not get under it. Also pull each sand peg out along its strap to see how much it holds.
3. **Camel-lip test.** Record how long testers take to open it wearing oven mitts, then bare-handed.
4. **Sand test.** Bury the kit in dry sand, shake it out and try the lock. Repeat several times.
5. **Heat test.** Leave it a full day in direct sun. Check for warping and that the lock still works.
6. **Camper test.** At least 2 real campers use the bin for a night and give feedback. We count what's in it afterwards, and count bags left beside bins at the Liwa camps.
7. **Real camel test.** With an owner's permission at the Al Dhafra Festival (Madinat Zayed): dates sealed inside, film the camel's attempt. The owner handles the camel; nothing inside it could swallow.

## Plan to 15 December

| When | What |
| --- | --- |
| 10 Dec | Buy two identical bins, a luggage scale, a wind meter and sand pegs. Book a camel owner for 12–19 Dec. |
| 10–11 Dec | Lock designed and checked on the computer. Print the fit test, then the lock. Backup: a clip-lock lid, bungee cords and sand pegs. |
| 12 Dec | Bench tests: force to pull the lid open and to tip the bin (kg); wind speed at which the normal bin loses its bag (km/h). |
| 12–13 Dec | At least 2 real people test it overnight at a camp. Count bags left beside bins at Liwa. |
| 15 Dec | Results, photos and video uploaded to this repository. |
| After 15 Dec | Camel test, polish, cost per kit in AED, and a QR code for reporting full bins if time allows. |

## Risks

| Risk | Plan |
| --- | --- |
| Camels are strong and could knock it over | Anchor test with hard pushes; pegs go deep in sand. |
| No real camel available | Film the mitten test and the wind test; ask classmates with family camel farms. |
| Parts warp or break | Print in PETG, test in heat early, keep spare parts printed. |
| The bin gets full | The sticker tells campers to tie the bag and take it to their car or the collection point. We count bags left beside bins at Liwa to see if that works. |
| The lid lifts at a corner | Corner pull test. If a corner lifts enough for lips to get under, add a second lock. |
| Sticker wording is wrong | A native Arabic reader checks the Arabic before we print. |

## Sources

- [The plight of camels eating plastic waste](https://hdl.handle.net/11250/2764304) – Eriksen, Lusher, Nixon and Wernery, Journal of Arid Environments, 2021
- [Hundreds of UAE camels have died from eating plastic bags, study shows](https://www.thenationalnews.com/uae/environment/uae-recycling-hundreds-of-uae-camels-have-died-from-eating-plastic-bags-study-shows-1.1117788) – The National
- [UAE to ban wider range of single-use plastic products from January 1, 2026](https://www.arabianbusiness.com/culture-society/uae-to-ban-wider-range-of-single-use-plastic-products-from-january-1-2026) – Arabian Business
- [How Abu Dhabi nurtures camels, a thriving heritage](https://gulfnews.com/uae/how-abu-dhabi-nurtures-camels-a-thriving-heritage-1.103234048) – Gulf News
- [Messy campers risk UAE's wildlife with litter, experts warn](https://www.thenationalnews.com/uae/messy-campers-risk-uae-s-wildlife-with-litter-experts-warn-1.955997) – The National
- [Liwa International Festival 2027 to run from December 11 to January 2](https://tradearabia.com/News/488185) – TradeArabia
- [20th Al Dhafra Festival to kick off in Suwaihan](https://www.wam.ae/en/article/17hrxgn-20th-dhafra-festival-kick-off-suwaihan-tomorrow) – WAM
