# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | A1 Spotlight Curated Rail: a single, manually curated homepage rail with a human-curated label |
| Persona | Wanderers: low-engagement subscribers (41% of base, 1.1 sessions/week) who rely mostly on trending content (61%) and struggle to find films worth watching |
| Expected outcome | Wanderers start watching from curated picks in the same session instead of scrolling and leaving, which reduces first-month churn |
| Primary success metric | Homepage-to-play start rate (same session) for Wanderers |
| Baseline rate | 29% of homepage visitors currently start playing (all users) |
| Guardrail metric | Average weekly viewing sessions per Power User |
| Guardrail boundary | Must not drop more than 0.2 sessions/week (about 4%) from the 4.8 baseline |
| Second guardrail | Playback start failure rate. This catches technical harm, such as the rail breaking the homepage or playback, rather than engagement harm |
| Minimum Detectable Effect | +2 pts (29% → 31%) |
| Sample size per arm | About 8,250 Wanderers per group |
| Traffic split | 50 / 50 |
| Test duration | 14 days, starting and ending on the same weekday |
| Significance threshold | p < 0.05 (95% confidence, two-sided), with 80% power |

## Control vs. Variant
- **Control (A):** The current homepage relies entirely on algorithmic recommendations, such as "Because you watched" rows, which surface repetitive, near-duplicate franchise titles (UXR-02, BUG-1091). Wanderers open the app hoping to find something worth watching, scroll through generic and trending recommendations, and often leave without playing. This produces a funnel where 71% of homepage visitors browse but only 29% start playing and 11% reach a 30+ minute session. Wanderers average 1.1 sessions a week, 61% of their viewing is trending content and only 18% is curated.
- **Variant (B):** A single Spotlight Curated Rail added to the existing homepage. Everything else in the journey is unchanged.

Screens: (1) the homepage with the Spotlight rail, (2) the existing film details screen, (3) the existing playback screen.

Functional requirements:

Display a dedicated Spotlight rail on the existing homepage.
Curators manually select and order films, independently of the recommendation algorithm.
Display a visible human-curated label.
Every film shows its title and artwork.
Selecting a film opens the existing title details, with playback available.
Only show films available in the user's region and subscription.
Record impressions, selections and successful playback starts, linked within the same session.
Don't remove or disable any existing homepage discovery functionality.
- **Held constant (isolation check):** Identical across both arms:

App version and release build
Recommendation engine and algorithm, including all existing rows
Homepage layout, apart from the added rail, and existing rail order
Search, browse and filters
Title details screen and playback flow
Content catalogue and availability rules
Onboarding flow
Notifications, emails and in-app messaging
Pricing, subscription plans and promotions
Event tracking and definitions (impressions, plays, sessions)

Not in the variant: Hidden Gem badges (A3), "Why You'll Love This" labels (A2), mood entry points (A4) and any personalisation. These stay out so the result reflects only the rail.

## Hypothesis
> I believe that A1 Spotlight Curated Rail: a single, manually curated homepage rail with a human-curated label for Wanderers: low-engagement subscribers (41% of base, 1.1 sessions/week) who rely mostly on trending content (61%) and struggle to find films worth watching will result in Wanderers start watching from curated picks in the same session instead of scrolling and leaving, which reduces first-month churn, as measured by a +2 pts (29% → 31%) change in Homepage-to-play start rate (same session) for Wanderers within 14 days, starting and ending on the same weekday. We will protect Average weekly viewing sessions per Power User throughout the test.

## Shipping criteria
> We will **ship** if Homepage-to-play start rate (same session) for Wanderers improves by ≥ +2 pts (29% → 31%) at p < 0.05 (95% confidence, two-sided), with 80% power and Average weekly viewing sessions per Power User does not reach Must not drop more than 0.2 sessions/week (about 4%) from the 4.8 baseline after 14 days, starting and ending on the same weekday.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 14 days, starting and ending on the same weekday, no results reviewed before this date.
