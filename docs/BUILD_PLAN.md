# Hima – Camel-Proof Camp Bin Kit: Build Plan

Team M4 · Tatweer Hackathon Edition 2 · Track 1: Environment

## Summary

Hima (حِمى) is a 3D-printed kit that makes an ordinary campsite bin camel-proof, wind-proof and sand-proof, with no electronics. It has three parts: a lock that a camel's lips cannot open, a clamp that stops bags blowing out, and an anchor that keeps the bin standing in sand.

We build it as a retrofit kit, not a whole bin, because our printer cannot print a full bin. A kit also fits the bins municipalities already place at campsites. Testing happens at the Liwa International Festival camps and the Al Dhafra Festival, both running during the build phase.

## The problem

About one in 100 camel deaths in the UAE is caused by eating plastic left by campers and litterers ([The National](https://www.thenationalnews.com/uae/environment/uae-recycling-hundreds-of-uae-camels-have-died-from-eating-plastic-bags-study-shows-1.1117788)). The masses found in their stomachs hold plastic bags, rope and bottle parts, including caps.

- **Bins alone don't stop it.** The researcher behind the study says bags are often blown across the desert by wind even when people bin them properly. Open bins also let camels pull rubbish out.
- **The plastic ban doesn't solve it.** The UAE's 2026 ban covers thin single-use bags, cups, cutlery and plates, but exempts refuse bags ([Arabian Business](https://www.arabianbusiness.com/culture-society/uae-to-ban-wider-range-of-single-use-plastic-products-from-january-1-2026)). Bottles and rope are not covered.
- **Al Dhafra is camel country.** The region has 122,977 camels ([Gulf News](https://gulfnews.com/uae/how-abu-dhabi-nurtures-camels-a-thriving-heritage-1.103234048)), and winter desert camping is a weekend habit for many families ([The National](https://www.thenationalnews.com/uae/messy-campers-risk-uae-s-wildlife-with-litter-experts-warn-1.955997)).

## Design requirements

The kit must beat four things: camel lips, wind, sand and sun. Each has a pass/fail test, so every claim has a measurement behind it.

| Threat | Requirement | Pass test |
| --- | --- | --- |
| Camel lips | Opening needs two moves at once: press a small recessed button and slide the lid. Lips can grab and pull, but can't do both. | A tester wearing thick oven mitts can't open it in 60 seconds. Bare-handed, it opens in under 3 seconds. |
| Wind | Lid shuts by its own weight. A clamp holds the bag rim so the bag can't lift out. | No item leaves the bin at full leaf-blower power. A normal bin beside it loses items. Wind speed is read on a handheld meter. |
| Sand | No gaps where sand can jam the latch. Sloped top so sand slides off. | Latch still opens after the kit is buried in dry sand and shaken out. |
| Sun and heat | Printed in heat-resistant filament (PETG or ASA, not PLA). | No warping after a full day in direct sun, or 1 hour in a closed car. |
| Tipping | Anchor keeps the bin upright when pushed and pulled like a camel would. | Bin stays standing under a firm two-handed push and pull from each side. |

PLA softens at around 60 °C, which a dark surface in the desert sun or a parked car can reach. PETG handles more heat; ASA also resists UV but usually needs an enclosed printer.

## Sand clearing: passive design instead of motors

We will not use motors. Sand jams gears and wears out seals, and a motor needs a battery and solar panel that desert heat degrades.

The design clears sand without power:

- **Sloped, domed lid** so wind and gravity slide sand off instead of piling it up.
- **Raised base on the anchor** so the bin sits above drifting sand, not in it.
- **Sand-escape slots** at the bottom of the latch housing, so grains fall through instead of packing.
- **Brush strip around the lid** to keep fine sand out of the gap.
- **Few moving parts with wide gaps:** one latch and one hinge. Large clearances don't jam.

## What we build

The kit fits one standard bin we buy for the demo. We design every part to its measurements and buy two bins: one gets the kit, one stays normal as the comparison.

| Part | What it does | Made from |
| --- | --- | --- |
| Press-and-slide lock | Keeps the lid shut against lips, wind and tugging | Printed PETG + one small spring |
| Domed lid cap | Sheds sand, closes by its own weight | Printed PETG, in sections if the bed is too small |
| Bag-rim clamp ring | Grips the bag edge so wind can't lift it out | Printed PETG, snaps over the bin rim |
| Anchor brackets | Tie the bin to sand pegs so it can't tip | Printed PETG brackets + steel sand pegs + rope |
| Brush strip | Keeps fine sand out of the lid gap | Bought brush strip, glued to the cap |

**Print settings (starting point):** PETG, 0.2 mm layers, at least 4 walls, 40% infill on the lock and brackets. Print the lock so pulling forces run along the layers, not across them.

## Tests and evidence

1. **Wind duel.** Leaf blower at both bins, stepping up the speed. Record the wind speed at which each item (bag, bottle, wrapper) leaves the normal bin, and confirm nothing leaves the Hima bin.
2. **Camel-lip test.** Testers try to open it wearing oven mitts for 60 seconds, then bare-handed. Record times.
3. **Sand test.** Bury the kit in dry sand, shake it out, open the lock. Repeat 10 times.
4. **Heat test.** A full day in direct sun, plus 1 hour in a closed car. Check for warping and that the lock still works.
5. **Camper test.** At least 2 real campers use the bin for a night, at the Liwa festival camps or a family camp, and give feedback. We count what's in it afterwards.
6. **Real camel test.** With an owner's permission at the Al Dhafra Festival (Madinat Zayed): dates sealed inside, film the camel trying and failing. The owner handles the camel; nothing inside it could swallow.

## Plan to 15 December

- **By 10 Dec:** lock, lid cap and clamp designed and first prints done.
- **7–10 Dec:** bench tests: wind, camel-lip, sand, heat.
- **12–13 Dec:** field tests with campers and a camel.
- **15 Dec:** working kit tested with at least 2 real people; results and videos added to this repository.
- **19 Dec:** final MVP and all proof submitted.

## Risks

| Risk | Plan |
| --- | --- |
| Camels are strong and could knock it over | Anchor test with hard pushes; pegs go deep in sand. |
| No real camel available | Film the mitten test and the wind duel; ask classmates with family camel farms. |
| Parts warp or break | Print in PETG, test in heat early, keep spare parts printed. |

## Sources

- [Hundreds of UAE camels have died from eating plastic bags, study shows](https://www.thenationalnews.com/uae/environment/uae-recycling-hundreds-of-uae-camels-have-died-from-eating-plastic-bags-study-shows-1.1117788) – The National
- [UAE to ban wider range of single-use plastic products from January 1, 2026](https://www.arabianbusiness.com/culture-society/uae-to-ban-wider-range-of-single-use-plastic-products-from-january-1-2026) – Arabian Business
- [How Abu Dhabi nurtures camels, a thriving heritage](https://gulfnews.com/uae/how-abu-dhabi-nurtures-camels-a-thriving-heritage-1.103234048) – Gulf News
- [Messy campers risk UAE's wildlife with litter, experts warn](https://www.thenationalnews.com/uae/messy-campers-risk-uae-s-wildlife-with-litter-experts-warn-1.955997) – The National
- [Liwa International Festival 2027 to run from December 11 to January 2](https://tradearabia.com/News/488185) – TradeArabia
- [20th Al Dhafra Festival to kick off in Suwaihan](https://www.wam.ae/en/article/17hrxgn-20th-dhafra-festival-kick-off-suwaihan-tomorrow) – WAM
