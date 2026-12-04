---
layout: post
title: "More Babies?"
date: 2026-12-04 13:26:00+0900
description: "Understanding the recent birth rate increase of South Korea"
categories: hobby fun demographics
giscus_comments: true
related_posts: true
thumbnail: /assets/images/2026-09-22-23-38-19.webp
---

Back in 2022 I was drawing graphs like this:

![graph up to 2020 showing babies per year plummeting to less than a third over forty years](/assets/images/2026-09-21-20-58-19.webp){: width="600" .center}

... which, you know, doesn't look great.

So when I went to Korea a few months ago, I was surprised to hear a few people who remembered this interest of mine saying "did you hear the birth rate went up? Things are getting better!"

This is how much better they got:

![graph up to 2025 showing small uptick in babies starting from 2024](/assets/images/2026-09-21-20-56-58.webp){: width="600" .center}

Notice the little uptick at the end? Yeah, that's the birth rate increase. It's honestly not much and might just be a hiccup before further decline, but maybe it's a start.

Even knowing the rapid birth decline in the late 2010s was unsustainable, I was fascinated at this pause. What has stopped getting worse? How more babies?

Disclosure: all words and analysis are from myself. I got typo checks and a few color recommendations from LLMs.

## Answer 1. It's the firstborns

One quick thing to do is to split the babies by whether they are firstborn, second-born, etc.:

![graph stratifying births by birth order showing clear uptick in firstborns, muted increase in secondborns, continued decrease in third and fourthborns](/assets/images/2026-12-04-11-47-03.webp){: width="600" .center}

Immediately, we can tell that almost all of the birth increase of 2024 and 2025 has been driven by an increase in firstborn children. Second-born children have increased by a very small amount from 2023 (+4,838), while third- and fourth-born children have continued decreasing.

As a result, the proportion of firstborn children has increased above 60% for the first time:

![proportion graph of nth-borns, showing firstborn proportion increasing above 60% in 2023 at the expense of thirdborns+](/assets/images/2026-09-21-21-35-32.webp){: width="600" .center}

The optimistic way of reading this is that there has been a big cohort of newly-weds who are having their first baby. Under this reading, we would see the ratio of second-borns recovering in the next few years.

If the firstborn proportion stays roughly similar as years go by, though, this would represent a shift in family patterns that birth rates may not represent, towards even smaller families than in the 2010s. Back then, even despite declining births, _family composition_ itself remained remarkably stable, with firstborns representing about 50% of babies for the thirty-year span of 1990-2020. This might be changing.

## Answer 2. It's from 34+ y/o mothers

An important concept in understanding where babies came from is the age-specific birth rate (ASBR). Age specific birth rate refers to the ratio (babies born to mothers of age X)/(total women of age X) in a specific year. For example:

|Age|Babies Born in 2020|Total women of age|**ASBR**|
|--|--|--|--|
|20|986|642242|986/642242=0.0015|
|25|4530|727952|4530/727952=0.0062|
|30|20439|677332|20439/677332=0.0301|

In case you didn't know, the concept of ASBRs (also called ASFR for fertility rate) is fundamental to the commonly cited "birth rate", because "birth rate" is often Total Fertility Rate (TFR), which is the sum of ASBR values in a particular year. TFR represents the expected number of babies a woman would have if the current age-specific birth rates held for the entirety of her child-bearing life.

By comparing ASBR statistics over years, we can understand whether women of certain ages are having proportionally more or fewer babies. There are different ways of visualizing ASBR evolution over time. Here is a visualization showing how ASBR changed from 1981 to 2025:

![heatmap of ASBR over years. It is bright on left and dim on the right, with the heated region gradually moving up as graph goes to right](/assets/images/2026-09-22-22-41-06.webp){: width="600" .center}

It shows the birth rate story we saw in the first graph in a different way. We can see two things: the bright part of the graph goes up as we get to recent times, showing how mothers have grown older as time goes by. Second, the heatmap has become noticeably dimmer in the last ten years, representing the decrease in birth rate.

In fact, the recent changes are hard to make out because they are so dim in the heatmap. This won't do, because we are trying to understand the baby rebound of 2025. So I made a new graph, comparing the ASBR of 2020 and 2025:

![bar plot showing ASBR decreasing until age 33, with a consistent increase after age 34](/assets/images/2026-09-22-22-17-57.webp){: width="600" .center}

There is a clean pattern: ASBR decreased for mothers aged 33 and younger, after which there is an increase. This means that women of 33 and younger are less likely to have children (indeed, substantially less likely: the average 30-year-old woman is roughly 25% less likely to have a child), while women of 34 and older are more likely to bear children. Thus, while birth rate is recovering, it isn't exactly a return to prior times; **mothers have become older**.

## Answer 3. The babies likely aren't from a COVID rebound

A key question: is the baby increase a "COVID rebound"? That is, did potential mothers postpone childbearing during the hectic days of the pandemic, then engage in ["revenge birthing"](https://en.wikipedia.org/wiki/Revenge_buying) in 2024-2025? One way of looking at this is to compare mothers born in 1980, who spent most of their childbearing age prior to COVID, and mothers born in 1990 who were directly impacted by COVID. Specifically, if a strong COVID effect existed, we would see cumulative birth rate for cohorts plateauing then rapidly rebounding to the level of previous cohorts.

Ready to look for that? Brace yourself, because you'll have to squint to see any recent plateau.

![cumulative birth rate by female birth year in south korea, 1981-1995](/assets/images/2026-09-22-23-38-19.webp){: width="600" .center}

This paints an even more damning picture than I was imagining. Each successive cohort of women has been having fewer children; there is _no_ birth cohort between 1981-1995 (and indeed up to 2000, although those graphs are short) that had higher births than its previous cohort at a given age. A shocking statistic is that for the 1981-born cohort, the average woman had 0.66 babies by the time she was 30 years old; for the 1995-born cohort, the average woman had 0.22 babies, a decrease of 66% in the span of 14 years - less than a single generation!

How can we square the fact that each cohort is having fewer babies than the one before, yet we see a birth rate increase for 2025? The best way is to remember how birth rates increased for 34+ year-old mothers. That is, a catch-up _is_ happening at later ages. It's just that in the cumulative birth plot above, cohorts have already "lost" so many babies relative to earlier cohorts by the 34 y/o point that the birth rate gains at older ages are simply not enough to bridge the gap.

To conclude, I don't see strong evidence for a COVID effect or a longer-term birth rate increase. Rather, that the 1995 cohort has the lowest ever birth rate at the 30 y/o point casts a pessimistic shadow on the birth rate recovery.

## Answer 4. There are more newlyweds

In South Korea, marriage is a large practical barrier/precursor to childbirth. See the graph below: despite a substantial increase in recent times, more than 94% of children are born to married couples.

![graph showing historical out-of-wedlock birth rate  of South Korea, with annotation at maximum point showing maximum value at 5.8%](/assets/images/2026-09-26-16-27-02.webp){: width="600" .center}

So to understand childbirth rates, it is important to understand marriage rates. Which tell a different story from births! If one looks at the marriage rate, they show a strong rebound from 2023 (unlike the births case), with the total number of marriages increasing by 25%:

![plot of marriages by year showing marriages dropping by more than 50% from 1990 to 2021, then increasing 25% from 2021 levels](/assets/images/2026-09-26-16-31-31.webp){: width="600" .center}

Furthermore, if we draw the cumulative marriage rate by age cohort, there is a clear pattern of catching up, unlike in the birth case:

![cumulative marriage rates in birth cohorts showing younger cohorts catching up with older cohorts](/assets/images/2026-12-03-23-44-33.webp){: width="600" .center}

Note how the younger cohorts, like the 1997 cohort, previously had lower cumulative marriage rates than the 1996 cohort, but now have reached 1996-cohort levels. This suggests in 2020-2025, COVID may have temporarily decreased marriage rate in 2020-2023, and once the effects of COVID subsided in 2024-2025, marriage rate recovered.

Now, observe the following:

1. The number of marriages has increased substantially from 2023 to 2025.
2. The number of newborns has not increased as substantially from 2023 to 2025.
3. The number of marriages has historically been closely tied to newborns.

So, there is a tension. There are two possible resolutions to this:

1. The marriage-to-birth ratio has not changed, and people only start having babies after 2+ years of marriage. Under this model, the lower number of babies relative to marriages is due to the COVID-delayed marriages, and we should expect the birth rate to track the marriage rate (i.e., increase by 25% relative to 2023 levels) with some delay.
2. The connection between birth and marriage is growing weaker, such that people are having fewer babies in the early years of their marriage. Under this model, we might not expect the birth rate to increase as much as the marriage rate increased.

## Answer 5. Newlyweds are having proportionally fewer babies

Spoiler alert: married couples _are_ having fewer children on average.

Let's first look at an easy-to-understand statistic. How many children are married couples having on average within the first year of their marriage? If this looks roughly constant, that would support the hypothesis that babies are just delayed behind marriages. If this is decreasing, we shouldn't expect the 25% jump we see from increased marriages.

![births within 1 year of marriage decreasing by half from 1993 to 2025, with a recent drop in 2024-2025](/assets/images/2026-12-04-12-25-14.webp){: width="600" .center}

It turns out, even as birth rate relative to the population increased in 2025, the number of births per marriages in the first year actually decreased by 13% relative to 2023. Thus, total births only managed to increase because there was a 25% increase in marriages. We can do a simplistic sanity check to compare 2025 and 2023: 2025 has 1.25 times more marriages and roughly 0.87 times fewer births per marriages, translating to 1.088 times more births for 2025. In reality, we see 1.104 times more births, so this is fairly close.[^1]

We can next do a cohort-based analysis, tracking how many cumulative babies couples who married in year X had. This reveals a remarkable pattern[^2]:

![cohort-level cumulative births are almost identical for marriages in 2010-2016, but start to steeply decrease from couples married in 2017](/assets/images/2026-12-04-02-14-18.webp){: width="600" .center}

Among couples married between 2010 and 2016, there is almost no difference in the cumulative birth rate curve: the lines are practically indistinguishable. However, starting from 2017, we start to see married couples having increasingly fewer babies relative to their marriage duration. Couples married in 2021 now have almost exactly one baby on average, four years into their marriage; this is a ~30% decrease in just five years, relative to couples married in 2016 at the same duration. This is another indication, along with the increase in firstborn proportion, that family composition has started to change from its statistically stable form in the 2010s.

## Conclusion

How were there more babies in 2025? We can summarize:

1. Marriages, an important cultural precursor to having babies in Korea, increased by ~25% relative to 2023.
2. Births per marriage among newlyweds, however, _decreased_ by ~13% relative to 2023.
3. There is a likely family composition transition happening, hidden beneath the birth rate statistics: families with more than one child are becoming rarer, while mothers are becoming older.

My goal, in understanding how babies increased in 2025, was ultimately to assess whether this was a sign of more babies to come, or whether it seemed a temporary phenomenon. As of now, the picture isn't rosy. If, as some suggest, the increase in marriages is a COVID holdback and will thus drop in the coming years, this would translate to birth rates even lower than in 2023. Even if the marriage rate stays in its 25% elevated form, the lower births per marriage statistic suggests this will not automatically translate to 25% more babies. 

To be clear, my expectations were wrong before, and could be wrong again. In 2022, I was thinking "wow, birth rate and marriage rate keep dropping, they can't keep on getting worse, but I don't think they'll go up soon". I was wrong about this. We'll see if I'm right in the next few years.

## Footnotes

[^1]: The marriage-based analysis cannot capture babies born out of wedlock. Such babies have been rapidly increasing and are responsible for around a 1%p increase in births when comparing 2023 to 2025. This means the 1.088 number, along with the number of out-of-wedlock babies, explains almost all of the 10.4% increase in babies from 2023 to 2025.
[^2]: I was initially confused that the cumulative birth rate was plateauing at 1.75 for the 2010-2016 cohorts considering TFR hasn't been at that level in a while, but this makes sense because not everyone is getting married.