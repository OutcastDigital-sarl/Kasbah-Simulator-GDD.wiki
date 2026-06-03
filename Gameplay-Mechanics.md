# Gameplay Loop

1. Inspect and restore damaged rooms.
2. Furnish rooms with traditional or modern items.
3. Manage bookings and guest expectations.
4. Prepare meals, tea, and outside activities.
5. Handle environmental challenges (heatwaves, sandstorms, water shortages).
6. Earn reputation, money, and prestige within the community.
7. Expand to new kasbahs and hotels.

# Interactions

In Kasbah Simulator, players interact with the world primarily through hands-on first-person actions, reinforcing immersion and ownership. 
They can physically clean and prepare rooms, arrange furniture, repair structures, cook meals, pour tea, and guide guests through the Kasbah.
These tactile interactions make daily hospitality tasks feel personal rather than abstract menu management.

Players also engage in social interactions through limited dialogue choices with guests, staff, locals, and suppliers. These conversations can unlock quests, negotiate prices, resolve conflicts, and shape the Player's reputation. 

Environmental interactions, such as managing water reserves, securing buildings during sandstorms, or adjusting services, require constant player attention. Together, physical, social, and environmental interactions allow players to directly influence their establishment’s atmosphere, reputation, and long-term success.

## Hospitality Gameplay Examples
* Room cleaning and preparation (spatial arrangement puzzle).
* Cooking traditional meals (rhythm/recipe).
* Tea pouring (precision/timing).
* Managing staff scheduling, complaints, and requests (logic).

# Rules

In Kasbah Simulator, players operate within a set of clear but flexible rules that balance realism, strategy, and player freedom. 

The player must maintain hospitality standards, such as cleanliness and basic guest comfort, to remain operational and profitable, while managing resources like water and power, food inventories, and the player's Energy. 

Ignoring environmental conditions (heatwaves, sandstorms, seasonal demand) or guest needs will result in reputation loss (in the form of negative reviews on the in-game Trelp app) and reduced income.

At the same time, financial constraints, local regulations, and social relationships set boundaries, but do not force a single “correct” playstyle. 

While success is achieved by understanding and respecting these rules, making informed trade-offs, and adapting to the harsh desert environment rather than by following scripted solutions.
 
## Staff & Management
* Hire cooks, cleaners, guides, and guards.
* Train staff in new services and traditions.
* Resolve conflicts and fatigue.
* Nightly rates and seasonal pricing.
* Supply chains (supplies, food, linens).

## Life Sim Elements
* Customizable player living quarters.
* Relationships with the locals.
* Exploration of the town and the surrounding desert landmarks.
* Optional photography through the in-game smartphone.

# Game Systems

The game is built around interconnected systems that support immersive hospitality management and long-term progression.

## Player ENERGY System
In place of a traditional Health Bar or Stamina Bar, the player has an Energy Bar that serves as both health and movement. The bar shrinks with usage and can be refilled by sleeping and by consuming food and drinks. In addition, the closer the player gets to the map's limits, the stronger the desert effect becomes, until the player passes out from heatstroke during the day and freezes at night.

When the player's energy bar reaches 0%, they pass out and respawn at the Hospital with 20% energy and no cash in their pockets.

The player starts with a full 100% ENERGY bar.
* Walking: -0.1% per step (-0.5% in the desert).
* Running: -0.5% per step (-1% in the desert).
* Not Sleeping: -5% every hour after 24 hours without sleep.

Being physically hit will also lower the ENERGY bar:
* Being slapped by an NPC: -5%
* Hit by a bike or motorbike: -10%
* Hit by a small vehicle: -40%
* Hit by a large vehicle: -60%
Hitting NPCs with a vehicle does not kill them, as the concept of death does not exist in the game. When hit, NPCs will fall or ragdolland stand up again.

### Energy Restoration
* Sleeping 8 hours: +100%
* Eating Snacks: +10%
* Drinking Coffee/Tea/Energy Drinks: +25%
* Eating an actual meal: +50%

## Hotel Customization System
A customization and building system allows players to repair, upgrade, and expand kasbahs using a modular approach, affecting room capacity, comfort, and amenities like swimming pools and hammams.

### Building Types
_1. Starter riad upgrades_
 * Window and bed repairs.
 * Sealing fans for the rooms.
 * New fountain.
 * +2 additional rooms.
 * Breakfast kitchen + Tables.
 * Postcard stand at reception (additional income).
 * Vending Machines (Coffee/Snacks).

_2. Hotel upgrades_
 * Window and electrical grid repairs.
 * Air conditioners for the rooms (electric bill applies).
 * +4 Additional rooms.
 * Small Coffee Shop.
 * Small Gift shop (additional income).
 * Hamam repairs.
 * Vending Machines (Coffee/Snacks).

_3. Bungalow motel_
 * Door, window, electrical grid, and water system repairs.
 * Air conditioners for the rooms (electric bill applies).
 * +4 Additional bangalows.
 * Swimming pool.
 * Bangalow-sized gift shop (additional income).
 * Vending Machines (Coffee/Snacks).
 * Grill restaurant.
 * Parking lot.

_4. Luxury palace hotel_
 * Window, electrical grid, and water system repairs.
 * Central air conditioners for the entire building (electric bill applies).
 * +6 Additional suits.
 * Swimming pool.
 * Tourist gift boutique (additional income).
 * Hamam repairs.
 * Classy restaurant.
 * Coffee Shop.
 * Parking lot.

## Reputation System
The reputation system governs guest satisfaction through the Trelp App on the player's in-game smartphone. Each guest will leave a star rating after their stay at your establishment. The average of all reviews is your Trelp Score; this score directly affects the number of guests, how long they stay, and the pricing you can set.

### The Star Rating works as follows:
* 1st Star: is based on cleanliness.
* 2nd Star: is based on guest waiting time.
* 3rd Star: is based on whether you have 40% of the upgrades.
* 4th Star: is based on whether you have 80% of the upgrades.
* 5th Star: is based on whether you have 100% of the upgrades.

### Overall hotel Trelp Score works as follows:
* 1st Star: +5% guest increase and price increase.
* 2nd Star: +10% guest increase and price increase.
* 3rd Star: +20% guest increase & +15% price increase.
* 4th Star: +25% guest increase & +20% price increase.
* 5th Star: +30% guest increase & +30% price increase.

## Guest System
This system introduces procedurally generated visitors with unique needs, personalities, and unfolding quests. It is tied to the Reputation System, which tracks the player’s standing through the in-game Trelp review app, unlocking new guest types.

### Guest Types
_1. Backpackers_
 * Short stays.
 * Low to no money.
 * Can run away without paying.

_2. Out-of-town families_
 * Medium to long stays.
 * Will do all available activities and spend money at the upgrade shops.
 * Will leave the room(s) very dirty.

_3. Artists and writers_
 * Long stays.
 * Will spend money at the upgrade shops and vending machines.
 * Can run away without paying if not comfortable.

_4. Foreign tourist groups_
 * Short stays.
 * Will do all available activities and spend money at the upgrade shops.
 * Can leave the room(s) very dirty.

_5. Wealthy tourists_
 * Medium stays.
 * Will do all available activities and spend money at the upgrade shops.
 * Will leave the room(s) very dirty.
 * Will pay any price for a fully upgraded property.

## Staff Management System
Supporting these are the Staff Management System, which handles hiring, training, and scheduling, and the Money Management System, which controls pricing, expenses, expansion, and long-term growth across multiple properties.

### Generic Staff Types
These types of staff can be integrated into all types of properties.

**1. Receptionist**
 * Automates the check-in and check-out processes for guests.
 * Payment: 2000 MAD/Month.

**2. Cleaner**
 * Automates the cleaning of the rooms after guest check-out.
 * Payment: 200 MAD/Room.

**3. Porter**
 * Automates the carrying of guests' luggage to the rooms.
 * Payment: 100 MAD/Day

**4. Security guard**
 * Automates the capture of guests who leave without payment.
 * Payment: 2500 MAD/Month

### Upgrade Staff Types
1. Breakfast Kitchen Cook
 * Old lady who makes Moroccan breakfast food.
 * Payment: 1000 MAD/Month

2. Gift Shop Attendant
 * A young man who manages that gift shop.
 * Payment: 1500 MAD/Month

3. Swimming Pool Cleaner
 * A middle-aged man who cleans the swimming pool every day at night.
 * Payment: 1500 MAD/Month

4. Parking Lot Guard
 * An old man who guards the vehicles in the parking lot day and night
 * Payment: 1000 MAD/Month

5. Coffee Shop Staff
 * Coffee machine attendant
 * Waiter
 * Payment: 1500 MAD/Month (each)

6. Hammam Staff
 * Female Masseuse
 * Male Masseuse
 * Payment: 2000 MAD/Month (each)

7. Restaurant Staff
 * 2 Cooks
 * 2 Waiters
 * Payment: 2500 MAD/Month (each)

### Guest Activities
These activities are available at the Tourist Tours Agency for a price and for an additional income stream.
1. Tourist Guide
 * Price:
 * Income: 

2. Horse Tours
 * Price:
 * Income: 

3. Camel Tours
 * Price:
 * Income: 

4. Quad Bike Tours
 * Price:
 * Income: 

5. Bivoics
 * Price:
 * Income: 

6. Hot Air Balloon Tours
 * Price:
 * Income: 

## Money Management
_**Cash:**_:
All in-game transactions are done in cash. The player must go to ATMs scattered across town to withdraw cash. If they use a different bank than their own, they will be charged a 6 MAD banking fee.
Whenever the player passes out from low Energy or from being hit, they lose 20% to 70% of their cash.

_**Bank**_:
Any money within the player's bank account is unusable until it is withdrawn from an ATM. Staff salaries and operational business costs are directly taken from the player's bank account. 

## Environmental Systems
_**Day/night & Temperature Cycles**_

1 in-game Hour = 1 IRL Minute | 1 in-game Day = 24 IRL Minutes

Daytime length = 13 Minutes (6 AM to 8 PM) (Temperature between 25c to 30c)

Night length = 11 Minutes (9 PM to 5 AM) (Temperature between 15c to 20c)

Dawn = 1 Minute (5 AM to 6 AM) | Dusk = 2 Minute (7 PM to 9 PM)

_**Sandstorms**_
Sandstorms cloud the playable area in a thick, sand-colored fog and can affect guest travel and bookings.

_**Seasonal tourism highs and lows**_
During school vacations, the number of guests can double depending on the player's upgrades and Trelp Rating.

# 
Together, these systems create a cohesive experience where operational decisions and environmental awareness shape the success and identity of the player’s hospitality empire.
