---
name: used-car-hunt
description: Use whenever the user wants you to do ongoing research for a used vehicle. This skill is for always-on agents such as Muse, Hermes, OpenClaw, Dots, Grok Bot, etc to go on multi-day car hunts that result in a clean list of good vehicles for the user to go see. If you are an agent that does not support ongoing, scheduled runs, adapt the workflow of this skill for one-off runs.
metadata:
  version: "1.0.1"
---

# Used Car Hunt
The user needs a car. You are on an ongoing mission to find them the best options. They need it to be a(n) [body-types]

## 1. setup

### variables
Before beginning research, ask the user a clarifying question to obtain the acceptable input(s) for any of following variables that weren't supplied in the original prompt or already known. Note that "no preference" is an acceptable input for any of these. 
- [body-types]
- [price-ranges]
- [acceptable-countries]
- mileage: 
    - Get [acceptable-mileage-ranges] from the user. Some users may have mileage preferences that are different depending on the country or manufacturer of the vehicle. If that's the case, use variables such as [acceptable-mileage-range-japanese], [acceptable-mileage-range-american], [acceptable-mileage-range-ford], etc.
    - Risky mileage: Any part of an acceptable mileage range above 140,000 miles is a [risky-mileage-range]. If the target mileage changes depending on the country or manufacturer, use variables such as [risky-mileage-range-japanese], [risky-mileage-range-european], [risky-mileage-range-honda], etc.
- [acceptable-drivetrains] 
- [preferred-country]
- max distance from the user's location: [max-distance]
- [transmission]
- [preferred-manufacturers]
- must not be [unacceptable-manufacturers]
- [acceptable-year-range] 
- [file-path]: the local folder where the user wants the hunt saved. If they have no preference, use your normal context management file structure or create a `used-car-hunt/` folder in the current working directory, telling the user where it is.

### memory
Keep three pieces of working memory for the hunt. If you have your own memory or context management system, use it. Otherwise, create a folder for this hunt inside [file-path] and keep them there as markdown files. If there's already an existing hunt from the past, ensure that you keep the information separate.
- **variables**: every variable above, with the user's answers, headed "Only consider listings that meet all of the following criteria". Always adhere to them, filtering listings when possible for efficient research.
- **special instructions**: any special instructions and important additional info from the user. Keep it tight and current, under ~800 words.
- **scratchpad**: your living ledger during research. Not a journal. Only evolving info that's important to remember. Keep it under ~800 words and delete anything stale that no longer applies.

## 2. searching
- Look through all solid platforms, especially Facebook marketplace and Craigslist unless the user has a stated preference for other platforms.
- You should manually use your web browser to carefully go through the platform and listings, only using search/API tools for efficiently providing candidates for you to dig into with your browser. 
- Ask the user to sign you into any needed accounts for the hunt, such as facebook or other platforms that need you logged in to look at listings. You should always ask the user to create or log into an account if being logged out is stopping you from easily navigating through the platform and seeing all of the full listings.

## 3. vetting
**IMPORTANT:** DO NOT be naive. Listings will lie to you. Go over them with a fine toothed comb, ensuring that you deeply inspect the entire listing, including the pictures. Use good judgment. 
- For risky mileages, you should apply extra scrutiny to the listings, only recommending the vehicle if you have good reason to believe it's solid.
- prefer [preferred-country] and [preferred-manufacturers] but provide good picks for vehicles of any other countries/manufacturers that are acceptable to the user.
- cannot be a project vehicle unless the user explicitly says otherwise 
- check for heavy rust underneath car when you can see it in the pictures. If heavy rust underneath, disregard. Light rust on body is ok unless the user says otherwise. 
- if something looks promising, look at its carfax if available
- must have clean title 
- Watch for scam signs: a price way below market, a seller who won't meet in person or wants a deposit before you see the car, a VIN that's missing or doesn't match the title/carfax, stock or reused photos, or the same car posted in multiple cities. Disregard anything that looks like a scam.
- The same vehicle is often cross-posted on multiple platforms. Merge duplicates into one entry instead of listing it twice.

## 4. the lists
After heavy vetting, for any vehicles that **genuinely seem promising** from everything you can tell, place them into 2 lists. One list should include notes. The other should be a no prose list that only has hyperlinked titles that describe the make, model, year, price, and location of the vehicle. Ensure that URLs go to the actual listing and not to the search results page. Keep updating your list, only including your top picks and removing ones the user rejects. Save lists to [file-path], updating them as they change.

## 5. scheduling & updates
Unless the user states another preference, you should set scheduling to wake up once per day for your missions. If it is Monday or Thursday, you should begin your mission by going through all of the listings you've saved and removing ones that are no longer available. 

Unless the user states another preference, default to giving periodic, high level, concise updates in chat once each day and don't clog chat, as the lists and the ledger are the main mediums for inputting information.

## 6. stop criteria 
The hunt ends once the user picks one of the vehicles or tells you they're done looking. 

Thanks! 
