To make a 1–7 generator using only a 1–5 generator (rand5()), you have a math problem: 5 does not divide evenly into 7.
The Lowest Common Multiple (LCM) of 5 and 7 is 35. We use 35 because it is the smallest number that can be divided perfectly by both 5 and 7.
Here is exactly how using 35 equalizes the probabilities in easy steps:
## 1. The Goal: Perfect Fairness
For a 1–7 generator to be fair, each of the 7 outcomes must have the exact same chance of happening.

* Total chance = 100%
* Each number (1 through 7) needs exactly $1/7$ of the total chance.

## 2. Why a Single rand5() Fails
If you roll a 5-sided die once, you only have 5 possible outcomes. You cannot split 5 outcomes evenly into 7 slots.
## 3. Step 1: Breaking 1/5 down to 1/35 (Generating the Pool)
By calling rand5() twice, you create pairs of numbers (like [1,1], [1,2]... up to [5,5]). This gives you $5 \times 5 = 25$ unique combinations.
Note: The quote you provided mentions scaling up to 35 by treating subsequent rolls as higher ranges (e.g., 1–5, 6–10, etc.) to simulate a 35-sided die. No matter how you combine the rolls, the goal is to create a pool of 35 equally likely outcomes.
Because every single outcome in this pool of 35 has a $1/35$ chance of occurring, the playing field is perfectly leveled.
## 4. Step 2: Grouping 5/35 up to 1/7 (Equalizing)
Now that you have 35 equal slots, you can distribute them evenly among your 7 desired targets (the numbers 1 through 7).
$$35 \div 7 = 5$$ 
This means you can assign exactly 5 slots to each target number:

* Target 1 gets slots: 1, 2, 3, 4, 5
* Target 2 gets slots: 6, 7, 8, 9, 10
* ... and so on, up to Target 7.

Because each target gets exactly 5 slots, and every slot has a $1/35$ chance, the total math for any single target is:
$$\frac{1}{35} \times 5 = \frac{5}{35} = \frac{1}{7}$$ 
## Summary
The LCM guarantees that the final pool of random outcomes (35) can be divided perfectly by 7 without any remainders left over. The modulo operator (%) in the code is just the programming shortcut used to automatically sort those 35 slots into 7 equal buckets of 5.
Would you like to look at the exact code snippet from the article to see how the modulo operator handles this sorting?

