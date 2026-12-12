# Celestial Earth (`celestial-earth`)

Unit-radius Earth globe plus a separate atmosphere-shell mesh for the camp-to-space visitor path (SPACE-03).

- DID: `did:q42:design:celestial_earth`
- Origin at mesh centre, +Y up
- Authored at radius 1 m; host scales from `OcsFrameNode.radius_m` (Earth 6 371 010 m)
- Atmosphere is a second mesh at radius 1.016
- Depicts host catalog `did:q42:cosmos:earth` / USRI `urn:omni:v1:physical:observable:standard:earth:wgs84`
- No baked AU-scale transforms
