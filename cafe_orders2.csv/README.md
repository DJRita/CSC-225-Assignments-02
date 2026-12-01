# Campus Cafe report
**By: Julie Dorchhuon**
Run it with: `uv run main.py`
## Data notes
<!-- In YOUR OWN words, at least 40 words. What did you find when you looked at the
data
BEFORE computing anything? How many of each oddity? What did you do about each
one,
and why? How did you decide what counts as a duplicate? -->
I found that there were lots of different capitializations of different menu items, which were 7.
I also found that there were some duplicates of orders, which were about 5.
I decided that what counts as a duplicate is when if the order is made with the same order_ID, within the same date, same hour, had the same item and quantity.
To prevent the duplicate orders from being added, I used "unique_df = df.unique()" and "console.print(df.height - unique_df.height)" which removes duplicate rows from the Polars DataFrame. Thus, I could prevent duplicate orders from messing with the final calculated revenue.
To prevent the item's capitialization from affecting the revenue calculation, I added ".str.strip_chars().str.to_lowercase().alias("item")", which ensured that all the item's titles would be read correctly.

## How I used rich
<!-- In YOUR OWN words, at least 80 words. Which rich pieces did you use, in which
of YOUR
functions, and why? Include ONE thing that went wrong or surprised you: what
you saw,
what you tried, what fixed it. -->
I used rich's style to add color to titles such as "Duplicates" and "Net Revenue".
I thought it would make the data more organized and I enjoyed experimenting with different colors.
I also used rich to add tables, rows, and columns.
I thought that the cafe owner would prefer to see the numbers stacked together in an organized table, rather than printed randomly.
What surprised me is when "df = pl.read_csv("data/cafe_orders1.csv")" didn't work and wouldn't read the csv file.
I tried adding "(truncate_ragged_lines=True)" or "(separator=")".
I'll be honest and say, I never figured out how to fix it.
I have a theory that it's because the cafe_orders1.csv file is formatted incorrectly, especially since I just copy-pasted it into the file. Or maybe my macbook is being difficult and it works on a different computer.
But, I know it should definitely be working, because the code is correct.
If it works for you Professor Casey, please let me know!

## My question
<!-- What extra question about the cafe did YOU choose to answer? Why would the
owner care? -->
The extra question I chose to answer is "What is all of the item's revenue from highest to lowest?"
The cafe owner would care because although we already know what the top 3 best-selling items, knowing the lowest-selling items would help the owner identify if they should need to order more supplies to make that item or if the item is so unpopular, it should be cut from the menu. When they add a new menu item, they could also potentially see how well customers like the item, such as seasonal flavors of coffee like Pumpkin spiced lattes.

---
- I, Julie Dorchhuon, wrote the "Data notes", "How I used rich" and "My question" sections
myself, without an LLM.
(no ChatGPT, Claude)