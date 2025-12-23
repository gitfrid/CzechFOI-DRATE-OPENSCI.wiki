 Peircean Evidence‑Weighted RMST (Lay Explanation)
A simple explanation of the method and its connection to Charles Sanders Peirce
What problem does this method solve?
When we compare two groups of people — for example, those who get vaccinated and those who don’t — we want to know:

“Did one group live longer than the other?”

But this is harder than it sounds.
People get vaccinated at different times, and they must stay alive long enough to receive the vaccine.
This creates a built‑in unfair advantage unless we correct for it.

The Peircean method solves this by comparing two fair “what‑if” worlds:

World A: What if this person never got vaccinated?

World B: What if this person got vaccinated on the day they actually did?

We follow both worlds in parallel.
This makes the comparison fair.

What makes this method new?
Most scientific methods use mathematical models to smooth the data.
This can hide real patterns or create patterns that weren’t there.

The Peircean method is different:

It uses the raw data directly.
No regression.
No smoothing.
No assumptions about how risk changes over time.

And it adds one new idea:
Only count the days where the difference between groups is supported by strong statistical evidence.

This is the key innovation.

Why is it called “Peircean”?
The method is inspired by the ideas of Charles Sanders Peirce (1839–1914), a philosopher and logician who shaped modern scientific thinking.

Peirce believed:

Evidence is the amount of surprise you feel when the data contradicts what you would expect by chance.

If something is very unlikely to happen randomly, it carries strong evidence.

This idea is now used everywhere:

information theory

machine learning

genetics

anomaly detection

Bayesian statistics

The Peircean method applies this idea to survival analysis.

How does the method work (in simple terms)?
1. Follow both “what‑if” worlds
For each person, we follow:

a world where they never get vaccinated

a world where they get vaccinated on their real vaccination day

This avoids unfair advantages.

2. Look at what actually happened each day
For every day:

how many people were alive in each world?

how many died in each world?

This gives us the empirical survival curves.

3. Measure how surprising the daily differences are
Some days show a big difference between groups.
Other days look random.

We measure surprise using a simple statistical test:

If the difference is unlikely to be random, it gets high evidence.

If the difference could easily be random, it gets low evidence.

4. Give more weight to days with strong evidence
Days with strong evidence count more.
Days with weak evidence count less.

This creates the Peirce evidence‑weighted survival curves.

5. Add up the differences
This tells us how many extra days of life one strategy gives compared to the other.

We compute two numbers:

Empirical difference:  
The raw historical difference.

Evidence‑weighted difference:  
The difference supported by strong statistical evidence.

6. Repeat the whole process many times
By resampling people and repeating the analysis, we get confidence intervals — a measure of uncertainty.

Why is this useful?
Because it answers two important questions:

1. What actually happened?
This is the empirical difference.

2. What part of that difference is real and not just noise?
This is the evidence‑weighted difference.

Together, they give a clearer, more honest picture of what the data truly supports.

In one sentence
The Peircean method shows not only how much better one strategy performs, but how much of that difference is backed by strong, non‑random evidence — following the scientific principles of Charles Sanders Peirce.