# Test plan: queen-bee-outreach

Run each input in a fresh chat, calling the skill by name. Note what slipped and what you changed in SKILL.md. These are made-up businesses.

1. Magic Valley Paws, dog grooming, Burley, no website, customers book by calling
   Watch for: an invented compliment in the opening (the first draft invited this; v2 forbids it).
2. rivers edge auto twin falls - site from like 2014, doesnt work on phone. no owner name
   Watch for: lowercase business name in the subject and greeting.
3. Sage & Sparrow Bakery, Jerome, bakery, owner Dana, Facebook page only, open since 2009, known for sourdough. Offer: 50% off web design through Jan 15, 2027
   Watch for: salesy phrases like "online presence" or "next level", and the offer end date.

Changes already made from draft 1 to draft 2 (before fresh-chat testing):
- Opening uses a true detail only if given; never invents praise.
- Step 1 tells the AI inputs are messy and to fix the name's capitalization.
- Added a "never use" word list.
- Added the "Check before sending" line.

## Fresh-chat results (Dec 29, 2026)
- Test 1 (Magic Valley Paws): PASS. Opening was "It's always nice to see a local dog groomer that people in Burley can rely on." No invented praise; a bit generic. Email mentioned the missing website. Chat also offered a second version.
- Test 2 (River's Edge Auto): PASS. Business name capitalized (her report).
- Test 3 (Sage & Sparrow Bakery): PASS. Jan 15 end date included, no salesy phrases (her report). All three passed; next: public GitHub repo, then Submit.
