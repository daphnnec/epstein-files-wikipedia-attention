# Who Wikipedia Watched: Public Attention After the Epstein Files

**Daphnne Chacon**

## 1. Introduction

Between November 2025 and January 2026, Congress and the Department of Justice released millions of pages of records connected to Jeffrey Epstein. Within days, the names of some of the most powerful people in the world were back in the headlines. But being in the headlines and being looked up are different things. This project asks who the public actually went looking for, how much that attention jumped, and whether it lasted.

I measure public attention with daily Wikipedia pageviews. When people hear a name in the news, one of the first things many of them do is look it up, which makes pageviews a reasonable stand-in for public curiosity. I pair that with the Jmail email archive, an interactive, searchable version of the released emails, to see how often each person appears in the files themselves.

My three research questions are:

1. Which public figures named in the Epstein files had the biggest disruption to their Wikipedia attention after the files were released?
2. Were people mentioned more often in the released emails disrupted more?
3. Do their Wikipedia articles mention Epstein today, or were those mentions removed in the months after the releases?

### Who this is for

This project is partly personal. I have worked for eDiscovery companies, where software helps legal teams search huge collections of emails for names and patterns, and I built software for the International Criminal Court. Jmail does for the public what eDiscovery tools do for lawyers, and that is what drew me to it.

Beyond that, the answers matter to two audiences. Journalists covering the case can use them to see which revelations actually reached the public and which passed quietly. Researchers who study reputation and public memory can use them as a case study of how closeness to a scandal plays out for different people. The contrast is stark: Andrew Mountbatten-Windsor was stripped of his royal titles, while others named in the same files carried on largely as before. This project does not measure consequences like that directly, but it measures one piece of them: how much the public paid attention.

Being named in the Epstein files does not mean someone did anything wrong. This project measures attention, not guilt.

## 2. Data

I combined three sources, all collected on November 14, 2026, using `notebooks/02_collect_and_clean.ipynb`.

**The Jmail email archive.** Jmail publishes its data as downloadable files at `https://data.jmail.world/v1/`. I downloaded the full email file (`emails.parquet`, about 330 MB) once, in a single request, and searched it locally instead of querying the server repeatedly. It contains 1,780,692 emails. Most come from the House Oversight Committee and DOJ releases. Two sets do not: 17,441 emails from a Yahoo account and 1,058 emails from Ehud Barak's account, both published by the leak group DDoSecrets and not released by the government. I removed both sets during cleaning (see below).

**Wikipedia pageviews.** The Wikimedia Pageviews API gives daily views for any article. I collected daily views by human readers (excluding automated traffic) for each person from August 1, 2025, through November 12, 2026, which is 469 days. Two articles were renamed during this period: Andrew's (formerly "Prince Andrew, Duke of York") and Mette-Marit's. Views to an old title are counted separately, so I collected both titles and added them together.

**Wikipedia article text.** Wikipedia keeps every version of every article. Using the MediaWiki Action API, I pulled each article as it stood on November 11, 2025 (the day before the first release), on March 1, 2026 (after the releases had settled), and on the collection date.

### The people

I studied 31 public figures whose names were widely reported in news coverage of the releases and who have English Wikipedia articles. They include politicians (Donald Trump, Bill Clinton, Ehud Barak, Peter Mandelson, Thorbjørn Jagland), business figures (Bill Gates, Elon Musk, Peter Thiel, Leon Black, Les Wexner), academics (Larry Summers, Noam Chomsky, Lawrence Krauss), royals (Andrew Mountbatten-Windsor, Sarah Ferguson, Mette-Marit), and others. I chose this list by hand, which is an important limitation I return to in Section 5.

### Cleaning

The first cleaning step filtered the email archive. I removed the two sets of hacked emails (17,441 Yahoo emails and 1,058 of Ehud Barak's emails), because they were not official government releases, and removed promotional mail such as newsletters, which the archive flags. This reduced the archive from 1,780,692 emails to 1,748,681.

The cleaning step produces two tidy tables, both in `data/clean/` and documented in `data/README.md`:

- `people.csv`: one row per person (31 rows), with their email mention count and how many times "Epstein" appears in their article at each of the three snapshots.
- `pageviews_daily.csv`: one row per person per day (14,539 rows). Days the API did not report are filled with zero views.

To count mentions, I wrote a search pattern for each person and counted the emails whose subject, sender and recipients, or body matched it. For example, Larry Summers' pattern matches "Larry Summers" and "Lawrence Summers" and "Lawrence H. Summers." Across all 31 people the archive holds 172,366 matching emails, with a median of 4,387 per person.

## 3. Methods

### Measuring disruption

For each person, I first calculated a **baseline**: their median daily views over the 60 days before the first release (September 13 to November 11, 2025). I used the median rather than the average because a single big news day can drag an average far up but barely moves the median. That mattered here. Andrew, for example, hit about 127,000 views a day in mid-October 2025 when he was stripped of his titles, but his baseline stayed at about 5,400.

I then looked at the three main releases:

1. **November 12, 2025:** the House Oversight Committee released emails from Epstein's estate.
2. **December 19, 2025:** the DOJ's first release under the Epstein Files Transparency Act.
3. **January 30, 2026:** the DOJ released more than 3 million pages.

For each release, a person's **disruption** is their average daily views in the 14 days starting that day, divided by their baseline. A disruption of 10 means ten times their normal attention. Their **biggest disruption** is the largest of the three.

### Comparing mentions with disruption

To test whether people mentioned more were disrupted more, I used a Spearman rank correlation. It ranks everyone twice, once by mentions and once by biggest disruption, and measures whether the two rankings line up. A value near 1 means the rankings match, near −1 means they are reversed, and near 0 means they are unrelated. I chose Spearman over the more common Pearson correlation because a few people had disruptions over 100, and with raw numbers those few would dominate the result. Ranking turns them into "first place" instead of giant values.

### Measuring how long attention lasted

For everyone whose daily views reached at least five times baseline in the two weeks after the January release, I counted the days from their peak until their views first dropped below twice their baseline. I also compared each person's median daily views in fall 2026 (September 1 to November 11) with their baseline.

### Checking for scrubbing

For each article, I counted how many times "Epstein" appears at each of the three snapshots and checked whether the current version has a section heading containing "Epstein." I flagged an article as reduced if it now mentions Epstein less than half as often as it did in March 2026.

The analysis is in `notebooks/03_analysis.ipynb`.

## 4. Findings

### Finding 1: The January release caused the biggest disruptions

The January 30 release, with over 3 million pages, mattered far more than the two earlier releases. For 29 of the 31 people, their biggest disruption came after it. The other two, Michael Wolff and Bill Clinton, peaked after the November release. Across all 31 people, the median disruption was 2.3 after the November release, 1.6 after the December release, and 13.7 after the January release.

The disruptions were large. 28 of the 31 people at least doubled their normal attention after one of the releases, and 18 reached ten times or more. The biggest were:

| Person | Baseline (daily views) | Biggest disruption |
|---|---|---|
| Larry Summers | 65 | 128× |
| Kathryn Ruemmler | 67 | 127× |
| Casey Wasserman | 218 | 75× |
| Peter Mandelson | 1,274 | 71× |
| Thorbjørn Jagland | 63 | 50× |

![Top five timeline](figures/top5_timeline.png)

*Each line shows daily Wikipedia views for one of the five most disrupted people, relative to their own pre-release baseline, with dotted lines marking the three releases.*

### Finding 2: Fame dampened disruption

The people at the bottom of the list are some of the most famous people in the world: Peter Thiel and Donald Trump (both 1.3×), Elon Musk (1.5×) and Bill Clinton (2.2×). This is partly a property of the measure. Trump already averaged about 52,000 views a day before the releases, so multiplying that is much harder than multiplying Larry Summers' 65. The ranking of baseline traffic and the ranking of disruption have a Spearman correlation of −0.86: the more attention someone already had, the smaller their disruption.

This helps explain the contrast between Andrew and Trump. Andrew's views rose to 8.1 times normal after the January release, while Trump's rose to 1.3 times. Both are deeply tied to the story, but Trump's attention was already so high that the releases barely registered against it. The measure cannot say whether the public cared less about Trump's connection; it can only say that the releases did not change how often people looked him up.

### Finding 3: More mentions did not mean more attention

![Mentions vs. disruption](figures/mentions_vs_disruption.png)

*Each dot is one person; people mentioned in more emails did not clearly see bigger or smaller jumps in Wikipedia attention after the releases (Spearman ρ = 0.08).*

The Spearman correlation between email mentions and biggest disruption was 0.08, essentially no relationship. Splitting the group at the median number of mentions, the more-mentioned half did have a higher median disruption (15.4× against 8.4×), but with only about 15 people per group a split like this can shift a lot with one or two people, and the rank correlation across all 31 people shows no consistent pattern. The clearest example is the top of the mentions list. Woody Allen matched 18,577 emails, more than anyone else, but his biggest disruption was only 3.7×. Kathryn Ruemmler matched a similar 15,782 emails and had a disruption of 127×. Larry Summers, with the biggest disruption of all, matched about 8,000.

Woody Allen's count should be read with caution, because his search pattern also matched the word "woody" on its own. Even setting him aside, the pattern holds: how often a name appears in the files did not predict how much the public looked that person up. This suggests that attention followed what news coverage chose to highlight, though my data cannot test that directly.

### Finding 4: Attention faded within about a month for most people, but not for everyone

Of the 27 people whose views reached at least five times baseline after the January release, the median took 25 days to fall back below twice their baseline. Woody Allen was fastest at 6 days. Others took much longer: Joi Ito 55 days, Thorbjørn Jagland 110 days and Kathryn Ruemmler 187 days. Larry Summers never fell back below twice his baseline during the period I collected.

By fall 2026, most people had dropped below their pre-release level. The median person's daily views between September and November 2026 were 0.71 times their baseline, and 22 of the 31 were below baseline. One reason is that the baseline period was not quiet: the Epstein story was already in the news in fall 2025, so those baselines may have been somewhat elevated. A few people remained well above baseline, most notably Summers (6.8×), Jagland (2.2×) and Ruemmler (1.8×). My data shows that their attention stayed high but cannot say why, since other news about them may also have played a role.

### Finding 5: Articles were not scrubbed; they grew

I expected to find at least a few articles where mentions of Epstein had quietly shrunk in the months after the releases. Instead, almost every article gained them. The median article mentioned Epstein 20 times before the first release, 46 times in March 2026, and 48 times today. 29 of the 31 articles mention Epstein more now than before the releases, including five that did not mention him at all beforehand: those of Noam Chomsky, Deepak Chopra, Steve Tisch, Casey Wasserman and Brett Ratner. Today, 30 of the 31 articles mention Epstein, and 25 have a section heading about him.

No article cut its Epstein mentions by half or more since March 2026. Seven had smaller trims, the largest being Peter Thiel's (from 55 to 40) and Elon Musk's (from 53 to 43). These counts cannot tell me whether those edits removed substance or just reworded text, so I would not call them scrubbing without reading the edits. The one article with no mention of Epstein at all is Woody Allen's, which had none before the releases either.

## 5. Limitations

**The people were hand-picked.** I chose 31 people who were widely reported in news coverage of the files. That means they were already famous and already linked to the story, and the results may not hold for the many lesser-known people named in the files. A random sample of names from the archive would be fairer.

**Name searches are imperfect.** A search pattern can miss nicknames, initials or misspellings, and it can match the wrong thing. Woody Allen's count is the clearest case, but common surnames are a risk throughout. Text extracted from scanned PDFs may also contain errors that break matches. I did not check the mention counts by hand.

**A mention is not a story.** The count says how often a name appears, not what the email says. A name in a mass-addressed email counts the same as a name at the center of a revealing exchange.

**Disruption is relative.** Measuring attention as a multiple of normal makes the most famous people look least affected. This is a real property of the measure, not only of the public.

**Pageviews show curiosity, not opinion.** A spike tells me people looked someone up, not what they thought of them afterward. It also cannot separate Epstein news from other news about the same person in the same window, which is a particular problem for people who are always in the news.

**The baseline was not quiet.** The Epstein story was already in the news in fall 2025, so some baselines are likely elevated, which would make their later disruptions look smaller.

**Article snapshots are coarse.** Counting the word "Epstein" at three points in time can detect large removals but not subtler changes, like softened wording or a mention moved out of the lead section. It also only covers English Wikipedia.

## 6. Ethics

All Wikimedia data came through its official APIs, not by scraping pages, so robots.txt does not apply. I followed Wikimedia's API policy: every request carried an identifying User-Agent with my name and university email, and the code paused one second between requests. The data is openly licensed and contains no information about individual readers.

Jmail publishes its data openly for download. I downloaded the email file once instead of querying the server repeatedly. The archive contains the names and email addresses of many private individuals, possibly including victims, so I handled it with care. I removed the two sets that came from hacks, searched only for the 31 public figures, and kept only one number per person: their mention count. No email text, addresses, or private individuals' names appear anywhere in my repository, and the raw archive is not committed.

Finally, being named in these files is not evidence of wrongdoing. I have tried to describe only what the data shows about public attention.

## 7. Conclusion

When the Epstein files were released, public attention surged, but not evenly and not where the files themselves pointed. The January release of over 3 million pages caused far bigger disruptions than the earlier releases. The people whose attention jumped most were not the most famous or the most mentioned; they were people like Larry Summers and Kathryn Ruemmler, who normally draw little attention and whose ties to Epstein became news. How often someone appeared in the emails had essentially no relationship to how much the public looked them up.

For most people, the surge faded within about a month, and by fall 2026 most were back below their pre-release level. But the written record held. Almost every article now mentions Epstein more than it did before the releases, and most have a section about him. I found no evidence of scrubbing.

There is a saying that you die twice: once when you physically die, and again the last time someone says your name. Something similar seems to happen to reputations. Public attention moved on quickly, but the record on Wikipedia did not.

If I continued this project, I would take a random sample of everyone named in the archive, check the name matches by hand, and look at what the emails actually say, not just how often a name appears.

## AI Use

I used AI to help format my thoughts into the proposal, to help write the collection, cleaning and analysis code, and to help draft and edit this report. All numbers come from my own notebooks and data. I also used AI to restore my earlier repository after I deleted it by mistake, and to merge its commit history into this one.
