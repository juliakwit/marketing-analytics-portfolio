# Flipping the narrative: campaign case study

How do celebrity campaigns turn public perception into a selling point? I compared two launches from the same week of July 2026: UPDATE energy drink with Kim Kardashian, and Fenty Skin with A$AP Rocky.

📄 **[Read the full case study (PDF)](Flipping_the_narrative_Julia_Kwit.pdf)**

## What I found
- **Joking about criticism gets people talking.** Kim's reel had fewer likes than Rocky's, but 2.2× the comments and 2.3× the shares.
- **The star brought people in, the product kept them.** UPDATE's searches tripled in its launch week, and most related searches were about the drink, not about Kim.
- **An established brand grows on social, not in search.** Fenty Skin's reel got ~260× the brand's usual likes, while Google searches didn't move.

## Data
| File | What it is |
|---|---|
| `data/trends_update_term.csv` | Google Trends, "update energy drink", US, weekly |
| `data/trends_update_daily.csv` | Google Trends, UPDATE searches, US, daily around launch |
| `data/trends_fenty_product.csv` | Google Trends, "fenty skin" and "hydra vizor", US |
| `data/trends_fenty_rocky.csv` | Google Trends, A$AP Rocky, Fenty Beauty, "sunscreen for men", US |
| `data/instagram_data.xlsx` | Campaign reels vs. regular brand posts, with formulas |

Google Trends values are an index (highest point in the chosen range = 100), not search counts. Twice, Trends *topics* dropped to zero where plain *search terms* did not, so the analysis uses search terms.
