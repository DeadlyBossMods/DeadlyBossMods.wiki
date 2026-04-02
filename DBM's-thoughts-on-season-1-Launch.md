## My Biggest Concerns With How Things Are Shaping Up

## Table of Contents
- [Core Issues](#core-issues)
- [As It Stands Now](#as-it-stands-now)
- [Elephant in the Room](#elephant-in-the-room)
- [What Hardcoded Mods Provide](#what-hardcoded-mods-provide)
- [Proposition](#proposition)
- [What Players Should Expect](#what-players-should-expect)

---

### Core Issues
1. Encounter devs are choosing which abilities are important for players, and they’re being extremely inconsistent about it. They decide what warnings are shown and how much emphasis those warnings get, often choosing to show as little as possible.
2. There is no ability to toggle bars/alerts when using the official API.

### As It Stands Now
1. **ENCOUNTER_WARNING:** Users are already asking why important abilities have no text alerts at all. I’m having to explain that, when using the official API, design has full authority on what’s flagged and what isn’t. My understanding is that design wants to avoid spam. I understand that sentiment. But as someone who has provided this functionality to players for nearly two decades, the solution is player agency.
   - Provide options to show or hide alerts, then make it easy for players to set them with as few clicks as possible (for example, one-click defaults based on role: tank, damage, or healer). Every ability important enough to have a timer is important enough (to somebody) to have text, and should be flagged.
2. **TIMELINE:** Timers have the opposite problem from text. Every ability under the sun has a timer (and it should). But again, players don’t have agency to toggle them. While users lack the ability to opt into text options per ability, they also lack the ability to opt out of timer options.
   - This is solved exactly the same way as #1.

### Elephant in the Room
- All of these problems go away by ignoring the Blizzard API and hardcoding timers and text alerts. It just requires solving for $x$, where $x$ is ability ID/name. This is basically annoying algebra using timer duration, severity, fight duration, and analyzed cast orders—any non-secret variable that helps identify what ability a timeline event represents. Trying to prevent this by hiding even more data is not a practical engineering solution, because there are many creative counters (already considered), such as scheduling, even if timer duration is secret.
- The end result is that boss mods can simply ignore the API and hardcode timers/text to solve all of the issues above. Users can once again toggle any alert they want on or off, and any timer they want on or off. This is the path everyone, including DBM, will take. Player agency is always king and will always be the driving force.

### What Hardcoded Mods Provide
- Restored player agency to toggle anything on/off based on preference.
- Improved accessibility. Even though sound registration APIs are nearly perfect (player agency over what has sound, and broad timeline support), this does not help players who cannot hear alerts. They rely on text.
- Restored ability for spell renaming. I know design and Ion have a hard stance against this, but as long as it’s still possible, it will still be done.
- Initial advantage for teams with the strongest analysts and coders. In other words, superior hardcoded mods will first exist in-house for RWF and provide competitive advantages over other teams and players not in the race. That still creates a “have vs have-not” gap, leaving things effectively where they were before Midnight and showing Blizzard has not fully achieved its goals yet. That gap eventually closes when private hardcoded modules become public after the race (as in the past), but it is still felt.

### Proposition
- **Short term**
  - In light of recent API updates, most issues won’t be resolved in 12.0.5 or even 12.0.7, and we’re likely looking at 12.1 before the encounter API has enough polish. I propose immediately de-secreting spell ID/spell name on timeline and warning APIs. Hardcoding will happen regardless, because official API limitations around accessibility and player agency are too steep to ignore. This removes the need for skilled analysts to “solve for $x$.”
  - Hardcoded timer/alert logic also becomes straightforward: “if spell == x then show text/timer.” This means access to these features becomes faster and available to everyone, without gatekeeping.
  - The gap between “haves” and “have-nots” gets much smaller. This serves as a temporary stopgap until the encounter API matures.
- **Long term**
  - If design ensures every warning is flagged (as timeline events already are), accessibility coverage gaps disappear.
  - If APIs exist to toggle which text and timers are shown (both for addons and in-game tools), players regain agency and become more satisfied with functionality. At minimum, this significantly narrows the gap between hardcoded mods and API-driven mods.
  - Once that is achieved, spell ID/name can be re-secreted (or left as-is if Season 1 results are satisfactory). Would this make hardcodes disappear for those determined to rename abilities? No. But it ensures people without top analysts/coders are not time-gated on feature parity. It also helps avoid addon-developer burnout from being forced to do more work for the same results.
  - It is worth revisiting the stance on spell renaming. If an official API were added for that too, hardcoded mods would be nearly eliminated and the cat-and-mouse arms race could effectively end. Still, solving the larger gaps addresses most of the issue.

### What Players Should Expect
- Addons will likely use Blizzard API at the start of a race/tier until enough data is collected to verify timers. PTR values rarely go live unchanged. Verification and implementation speed will vary by encounter difficulty and log availability. Normal/Heroic will likely come first. Mythic will likely be the most gated during RWF. For LFR, it depends on how different it is from Normal: if radically different, authors may not prioritize it; if similar enough, hardcodes should come quickly.
- This means that initially, even if the UI shows checkboxes for toggles, those toggles may not take effect right away, and you might not have full control over which warnings or timers are shown.
- Sound settings should work out of the box, since those rely on a different API that only registers sound when enabled; disabling an option also disables that sound.
- Any time a fight is hotfixed and timers or ability orders change, hardcodes can break until updated. DBM (and likely other addons) will probably implement validation so that if unexpected values are detected, hardcode behavior is ignored and fallback to Blizzard API is used to keep mods functional until hardcodes are restored.

### Difference between DBM and Bigwigs Approaches
* DBM is usually initially behind Bigwigs in regard to support spell renaming/hardcodes on bosses since DBM focuses on having better support for blizzards official api first with a hardcodes second approach.
* The advantage to DBM's approach is this means when a hardcode is NOT available, or for any reason blizzard hotfixes or changes a timer and breaks a hardcode. DBM always retains most features with its fallback feature. We still have bar colors, audio countdowns, and custom audio on all casts without a hardcode while BW hedges its bets on hardcodes (meaning BW actually relies on them to even support bar colors, custom audio alerts, and bar countdowns). Basically, each DBM module is two in one approach that follows a hardcode --> fallback method.
* I feel DBM's solution is more robust long term, especially if blizz tightens against our ability to hardcode in future.
* That said, DBM still quickly adds hardcodes and as of this post already has full support on LFR, normal, and heroic in voidspire and dreamrift with march in coming days. M+ work is also underway now and will progress quickly as well.
* Mythic hardcodes is going slower and that's mainly because the kind of logging that produces best hardcodes requires using a special logging tool built into DBM. However, DBM is working on educating others on how to better use that tool to speed this up going forward. In fact, you can learn more about it and how you can help contribute using link here: https://github.com/DeadlyBossMods/DeadlyBossMods/wiki/How-to-contribute-Midnight-Logs