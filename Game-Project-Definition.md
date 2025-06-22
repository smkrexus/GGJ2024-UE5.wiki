## Core concept
<sub><sup>The core concept of your game is a simple statement that describes what the player will get to do and what playing the game will be like.</sup></sub>

UNCERTIFIED is a simulation game. Players assume the role of a streamer, whose content focuses on engaging audiences with dares to give chiropractic adjustment at "targeted locations" often at the expense of the victim 🦴 

## Main features
### Design pillars
* **Simple Action, Explosive Results**: Take the most mediocre actions and turn up the exaggeration ([like this image](https://tenor.com/view/husky-sneeze-cute-gif-15211626))
* **Influencer**: Players star in their own stream to gain following and impact, at the cost of the victimized patient
* **Relatable yet expressive**: Stick to simplest forms to express emotions and reactions

### Game mechanics
* Mini-games related to cracking joints
* Responding to requests of patients
* Engage with your live audience through your stream to gain following & ratings

### Visual style
* Laid-back: Avoid serious or realistic interpretations, opt for relatable graphics of the capabilities of an average person
* Bright, vibrant colors: playful and cheerful atmosphere
* What it looks vs What it feels: Express internal feelings, emotions or actions through an external lens, similar to animated television series

## Target audience
| Player        | Why          | Appeal       |
| ------------- | ------------ | ------------ |
| Casual Gamers | Light-hearted experience without complex mechanics | Simple gameplay loop and short play mini sessions   |
| Content Creators | Potential for funny moments provides entertaining content | Game's simplicity allows for engaging content |
| Professionals | See a parody of their profession | Offers comic relief |
| `Add Player`        | `Add Why`          | `Add Appeal`       |

## Goals:
* Maximise progress each day to boost influence level through views & followers
* Start local, go global and be invited to home of influential person
* Unlock patients, emotes, finishers - Main Menu
* Unlock equipment (ASMR, lighting) - Main Menu

## Game Loop
### Choose scenario
* Each scenario comes with own challenges and rewards
* Spans over multiple days, each day lasting 15 minutes with ability to end day early
* Progression & summary is shown at end of each day until scenario end
* There may be one or more patients in each scenario
* You are just a streamer going into random clinics/homes to give chiropractic adjustment. You try to not get caught else be thrown out. How to get caught: volume is above certain decibel after crack. Player can use props to reduce volume.

***
### 1. Invite & Examine patient
* Patient(s) may be seated around the scenario, interact to choose table
* Identify pain points of patient (truncated set) with equipment

### 2. Start Session
* Improve patient comfort by crack joints of identified pain points or optional requests
* All pain points must be completed for session to be complete
* Rewards given based on comfort, review score and completion time

### 3. Reset chiropractor table
* Table is unable to be selected until cleaned
* Clean table with mini-game
* Find new patient and repeat step 1 until day completes

### Side Actions
* Search for equipment around the area
* Refill equipment (such as water / batteries)
* Audience requests / votes

## Scoring:
### Session:

**`COMFORT RATING`**
* mini-game increases/decreases this value based on game rating
* decreases over time if existing request is affecting comfort

**`ADJUSTMENT RATING`**
* Tracks adjustments and related ratings
* Number of bad adjustments / total number

**`Patient Review`**
*Average of `COMFORT RATING` + `ADJUSTMENT RATING`

**Rewards**
* Bonus followers based on `Patient Review`
***
### Real-time:

**`View Rate`**
* Each `Follower` gives a set / variable amount of `View Rate`
* Followers can be seen populating the screen

### Scenario
Each `scenario` has its own specified objectives (up to 3), with a score maximum of 3 stars

<sub>[What is scenario?](https://github.com/smkrexus/GGJ2024-UE5/wiki/Game-Project-Definition/#choose-scenario)</sub>
* Each star grants 1 `Influence Point` and is awarded under these conditions
* Complete all days in the scenario awards 1 star
* Complete all objectives awards 1 star
* Complete all objectives at max grade awards 1 star

**`Influence`**
* Each influence level defines `Influence Points` needed to reach next level
* Influence system is saved & used for progression
* Celebrate every influence level earned