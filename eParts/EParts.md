**Status:** Polishing, not released yet · **Version:** 0.1.0 · **Updated:** 2026-12-20
**Requires:** BlastCoreOS (newer than 0.2.3), UITK Framework

Five online shops with new car parts in the BlastCoreOS browser. They all run on one shop engine, but each one has its own look and its own strategy, so the player compares prices and picks a favorite. New parts only, no used or tuning parts.

## Shops
- **EParts** (eparts.com): every new part in one place. Categories are filters, not separate game shops. Vehicle picker in the corner (a brand or an exact car, with car photos from the game). Complete assembled engines and overstock deals (10-30% off). Delivery $50, free from $500, or Instant for $150
- **GripHouse** (griphouse.com): tires, rims, brakes and suspension. The wheel size is picked once for the whole shop. Delivery is always free, but there are never any sales
- **CrateWorks** (crateworks.com): engines and engine parts, like a paper catalog. A ready engine or a kit with all its parts. 8% off from 10 and 15% off from 20 of the same part. How busy the workshop is decides the build price and the wait. Settings: Creative or Easy, Medium, Hard
- **BoltBonus** (boltbonus.com): a members club. Points (Bronze 3%, Silver 5%, Gold 8%) pay for part of the next order
- **BulkPort** (bulkport.com): bulk import by the carton. One order is one container, by ship (7-14 days, the biggest savings) or by plane (4-7 days, up to 4 cartons). Four shipment stages with pictures

## Done
- One backend: catalog, prices, carts, orders and delivery, saved for each save slot
- Payment through Redline Bank. The player pays only for what is delivered, and a failed send is refunded
- Shopping list from the game and GarageOS: "Add shopping list" in four shops (not BulkPort), tires and rims in the right sizes
- One order is one game parcel, with the shop name in the BlastCoreOS calendar
- Each shop sends its own order e-mail to BlastCoreOS Mail
- Parcels missed after loading a save are delivered by the mod
- Pictures, logos and mail banners for every shop
- Tested in the game

## Next
- [ ] Balance the five shops after playing (prices, discounts, points, delivery times)
- [ ] CrateWorks: a quantity field in the order
- [ ] A license plates site (the concept is ready)
- [ ] Release on Nexus and GitHub
