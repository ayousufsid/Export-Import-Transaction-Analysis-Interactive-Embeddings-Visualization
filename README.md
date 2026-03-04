[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/hH3UhVRq)


## Task 1

This is a publicly available dataset found on the data.gov website. There is no license associated with it. It is published and maintained by EXIM. This dataset records all financial authorizations approved by EXIM, including loans, guarantees, insurance, and working capital facilities. It also documents multiyear facilities, amendments such as extensions, and periods when EXIM’s charter authority was limited. The dataset contains **51 thousand records with 34 attributes** , covering export-related authorizations approved by the EXIM. Each row represents a unique authorization or deal, identified by a unique identifier and deal number. 

The dataset has these **columns** : decision type (approved or not approved), decision date, effective/expiration dates, program category, policy type, product description, applicant, lender, exporter, and associated financial details such as authorization amount and guaranteed coverage. It also includes categorical fields like country, industry codes, and many more columns. The data contains varying degrees of missingness, with over 15,000 missing entries for Primary Lender column. In total, the dataset spans over sixteen years of U.S. export financing activity. 

**Potential users** include policy analysts, who may examine the impact of EXIM’s activities on U.S. trade; economists and researchers, who can study sectoral and geographic trends in export financing; and business stakeholders, such as exporters or lenders, seeking insights into financing opportunities or historical trends. **Use cases** range from evaluating trade policy effectiveness and assessing risk exposure by country or industry, to supporting transparency in federal financial operations and providing baseline data for academic research on international trade and development.


## Task 2

1. Who are the top companies that export/import in the US, and how does it vary over the years?
2. Which years have the most Minority-owned / Women-owned /Small business Authorized amount?
3. Which industries have the most money in ExIm?
   
4. How have authorization amounts changed over time (2006–2022) across countries? This links directly to the Authorization Amount and Fiscal Year attributes, helping uncover whether global events (like the 2008 financial crisis or COVID-19) influenced U.S. export financing trends.'
   
5. What industries or NAICS/SIC codes receive the largest share of financing? This question ties to the NAICS/SIC Codes and Industry Category fields and can reveal which sectors the U.S. prioritizes in its export strategy.
   
6. How does the geographic distribution of financing vary, both in terms of total amounts and the number of authorizations per country? Visualizing the Country attribute against financial totals could show regional trade priorities or identify underserved markets.

7. Which U.S. States are most active in exports supported by EXIM?

8. What are the risk patterns across geography, as reflected in authorizations that were approved/cancelled?
   




## Task 3: Task Abstractions

In this section, we translated the domain-specific questions from Task 2 into abstract tasks. For each question, we identified the **action** (what the user wants to do) and the **target** (the data they want to analyze). We also added our reasoning and reflections, showing how abstraction changed our perspective on the original questions.  

---

### Q1: Who are the top 5 companies that export/import in the US, and how does it vary during the years? 
- **Action:** Identify + Rank  
- **Target:** Exporters / Applicants  
- **Reasoning:** This requires ranking companies and highlighting the top 5.  
- **Reflection:** It seemed enough to just list the top 5. After abstraction, we noticed the real story may also lie in the **long tail of smaller companies** and their collective role.  

---

### Q2: Which years had the highest Minority-owned, Women-owned, and Small Business authorizations?  
- **Action:** Rank + Compare trends  
- **Target:** Yearly totals for different ownership categories  
- **Reasoning:** All three questions share the same structure; they just apply to different categories.  
- **Reflection:** At first, we treated them as separate questions. After abstraction, we realized these should be **analyzed side-by-side in one visualization** to clearly show relative changes.  

---

### Q3: Which industries receive the most EXIM financing?  
- **Action:** Ranking  
- **Target:** Industries (NAICS/SIC codes)  
- **Reasoning:** The task is to rank industries by financing amount.  
- **Reflection:** We initially thought it was just about naming the top industry. After abstraction, the deeper question became whether **a few industries dominate or if financing is more evenly spread**.  

---

### Q4: How have authorizations changed (2006–2022) across countries?  
- **Action:** Compare trends across categories  
- **Target:** (Industry × States) × Year  
- **Reasoning:** This is a three-dimensional question involving time, industries, and states.  
- **Reflection:** Initially, it looked like a simple time-series. After abstraction, we realized this is a **multi-dimensional analysis** that may require faceted or layered visualizations.  

---

### Q5: Which NAICS/SIC codes receive the largest share of financing?  
- **Action:** Ranking + Share analysis  
- **Target:** NAICS/SIC codes  
- **Reasoning:** This question is not just about totals, but about **shares of the whole**.  
- **Reflection:** At first, we only thought about the top code. After abstraction, we saw that the real insight is in whether **resources are concentrated in a few codes or distributed widely**.  

---

### Q6: How does the geographic distribution of financing vary?  
- **Action:** Compare + Map distribution  
- **Target:** Countries (both total financing and number of deals)  
- **Reasoning:** Two dimensions matter here: total amount and deal count.  
- **Reflection:** At first, we thought a single map would work. After abstraction, we realized **showing amount and count separately** would avoid confusion and give more clarity.

---

### Q7:  Which U.S. States are most active in exports supported by EXIM?
- **Action:** Rank + Compare distribution
- **Target:** U.S. States × Authorization Amount
- **Reasoning:** The task is to identify which states dominate in terms of EXIM-backed exports, comparing totals across all states.
- **Reflection:** Initially, this looks like a simple ranking by state. After abstraction, we realized the real insight comes from comparing relative contributions, spotting clusters of highly active states, and exploring whether export support is concentrated regionally or evenly distributed.


### Q8: What are the risk patterns across geography, as reflected in authorizations that were approved/cancelled?
- **Action:** Compare outcomes + Detect patterns
- **Target:** (Country × Decision Type) or (State × Decision Type)
- **Reasoning:** The task involves analyzing approval vs. cancellation outcomes geographically, highlighting regions with higher risk.
- **Reflection:** At first, this looked like mapping approvals vs. cancellations. After abstraction, we noticed the deeper value is in comparing ratios across geographies, detecting hotspots of instability, and examining whether cancellations correlate with specific regions or global events.

### Overall Reflection  
Through abstraction, we realized that many questions that seemed simple at first actually required deeper and analytical thinking. Instead of just naming “the biggest” or “the top,” most questions turned into **trend analysis, distribution checks, and concentration analysis**. We also learned that some questions (like Minority-owned, Women-owned, and Small Business) are best explored together, not separately. This step reshaped our perspective and gave us a clearer roadmap for designing meaningful visualizations in the next stage.  


## Task 4: Visualization Sketches

In this section, we designed 16 hand-drawn visualization sketches in total.  
- **Adnan** prepared 5 sketches.  
- **Sufyan** prepared 5 sketches.  
- **Burak** prepared 6 sketches.  

Each domain question from Task 2 is covered by at least two sketches. For every sketch, we describe the main idea, our design rationale, and our reflections (what worked, what didn’t, and how it differs from other sketches).  

---

### Adnan’s Sketches (5)

#### Sketch 1: Q4: How have authorizations changed (2006–2022) across countries?




![area chart vis](https://github.com/user-attachments/assets/be98d8cc-d336-45bd-bb32-8d17c0d99818)


**(A) Stacked Area Chart — Total Authorizations by Industry Over Time**
**Main Idea:**  
*Visualize how each industry’s share of total financing has shifted annually.*  

**Rationale:**  
*Stacked area shows both aggregate trends and relative contribution shifts.*  

**Reflection:**  
- Motivation: To detect long-term structural changes in supported industries.
- What worked well: Clear depiction of industry dominance vs. decline.
- What didn’t work: Can obscure smaller industries.
- Difference: Focuses on proportional composition as well as growth/decline.



#### Sketch 2: Q4: How have authorizations changed (2006–2022) across countries?

![heatmap vis](https://github.com/user-attachments/assets/9ca67fb1-e35e-4366-a9c9-79c8cfb64ae3)


**(B) Heatmap — Country vs. Year, Colored by Total Authorization Amount**

**Main Idea**: Show which countries received more financing in which years.

**Rationale**: Heatmaps highlight spikes and patterns (e.g., crisis years or COVID).

**Reflection**:

- Motivation: Connect EXIM funding to global trade events.
- What worked well: Quickly reveals anomalies in financing.
- What didn’t work: Large countries can dominate — normalization may help.
- Difference: Complements industry analysis by adding a geographic lens.

---

#### Sketch 3: Q6: How does the geographic distribution of financing vary?
![Sketch 3 - Adnan](./sketches/Adnan_sketch3_bubble.jpg)  


**(B) Bubble Chart — Countries by Authorization Amount (Y) vs. Number of Deals (X)**
**Main Idea:** Compare whether countries receive fewer large deals or many smaller ones.

**Rationale**: Bubble size and placement show tradeoff between frequency and volume.

**Reflection**:

- Motivation: To highlight underserved but frequent partners vs. few large deals.
- What worked well: Reveals nuanced financing structures.
- What didn’t work: Overlapping bubbles may obscure details.
- Difference: Goes beyond geography to transaction patterns.


#### Sketch 4: Q6: How does the geographic distribution of financing vary?
![Sketch 4 - Adnan](./sketches/Adnan_sketch4_choropleth.jpg)  
**(A) Choropleth World Map — Total Authorization Amount by Country**
**Main Idea**: Show the global spread of U.S. EXIM financing.

**Rationale**: Maps make geographic inequalities or clusters highly visible.

**Reflection**:

- Motivation: Identify regions of strategic trade focus.
- What worked well: Strong visual impact for highlighting regional priorities.
- What didn’t work: Doesn’t show how many transactions (just total amount).
- Difference: Focus on geography at macro scale.


---

#### Sketch 5 Q8: What are the risk patterns across geography, as reflected in authorizations that were approved/cancelled?
![Q8 B](https://github.com/user-attachments/assets/ed6b13fc-ef26-4703-82f9-002edbca12f8)
 

**B) Treemap — Deal Cancellations by Country (Area Proportions)**
**Main Idea**:
The treemap displays cancellations by geography using proportional rectangles, allowing quick comparison of country sizes while still showing the presence of many smaller players.

**Rationale**:
Treemaps are effective at visualizing hierarchical or proportional data with many categories, giving more variation for smaller segments.

**Reflection**:

- Motivation: To provide a more granular picture of cancellation patterns, especially among countries that don’t dominate the totals.
- What worked well: The layout emphasizes Mexico, Canada, and Turkey while still allowing viewers to see smaller contributors like France, Holland, and others.
- What didn’t work: Without temporal layering, the chart doesn’t reveal whether cancellations are recent or long-term.
- Difference: Compared to the pie chart, the treemap gives better visibility to small categories and conveys proportional hierarchy more effectively.

---

### Sufyan’s Sketches (5) 

#### Sketch 1: Q1: Who are the top companies that export/import in the US, and how does it vary over the years?

![Q1 A](https://github.com/user-attachments/assets/214afacf-44b2-4d08-ae9a-130861d2ffc2)



**(A) Bar Chart — Top 10 Companies by Total Authorized Amount**

**Main Idea**: Compare the cumulative financing received by the top companies.

**Rationale**: Bar charts allow quick ranking and precise comparison across firms.

**Reflection**:

- Motivation: Identify which companies dominate EXIM financing.
- What worked well: Simple, intuitive ranking of key players.
- What didn’t work: Doesn’t show how dominance changes over time.
- Difference: Focuses on overall leaders rather than their year-to-year trends.


---

#### Sketch 2: Q1: Who are the top companies that export/import in the US, and how does it vary over the years?

![Q1 B](https://github.com/user-attachments/assets/dfb2baab-396a-4f9f-957e-f2af493b2fe1)

 
**(B) Multi-Line Chart — Top 5 Companies Over Time (2006–2022)**

**Main Idea**: Tracks how the financing for top companies rises or falls annually.

**Rationale**: Line charts reveal temporal variation and highlight resilience or volatility.

**Reflection**:

- Motivation: Show whether certain companies dominate consistently or fluctuate.
- What worked well: Captures longitudinal trends.
- What didn’t work: Too many lines can create clutter — limit to top 5.
- Difference: Complements static ranking with dynamic evolution.
---

#### Sketch 3:  Q7:  Which U.S. States are most active in exports supported by EXIM?
![Q7 A](https://github.com/user-attachments/assets/f2da6d24-efec-44a7-8a1b-ea5b9ea944a6)

**(A) Choropleth U.S. Map — Authorization Amount by State**
**Main Idea**: Displays state-level distribution of supported exports.

**Rationale**: Geographic visualization clarifies which states rely heavily on EXIM.

**Reflection**:

- Motivation: To tie financing to local economies and state export bases.
- What worked well: Intuitive for policymakers.
- What didn’t work: Smaller states may appear less visible.
- Difference: Macro-level perspective across U.S. states.
---

#### Sketch 4: Q7:  Which U.S. States are most active in exports supported by EXIM?
![Q7 B](https://github.com/user-attachments/assets/83881956-084a-4242-9a21-f906380beeae)

**(B) Lollipop Chart  Top States by Total Financing**
**Main Idea**: A ranked list with dots/bars showing financing by state.

**Rationale**: Lollipop charts are cleaner than bars for highlighting rank + value.

**Reflection**:

- Motivation: Easy ranking for policymakers.
- What worked well: Highlights both leaders and mid-tier states.
- What didn’t work: Doesn’t capture year-to-year shifts.
- Difference: Complements map with precise ranking detail.
---

#### Sketch 5 Q8: What are the risk patterns across geography, as reflected in authorizations that were approved/cancelled?
![Q8 A](https://github.com/user-attachments/assets/5cd49b6c-6f5f-4cdc-bcc5-d45033f21868)

**A) Pie Chart — Deal Cancellations by Country** 

**Main Idea**:
The pie chart shows the proportion of cancelled deals across different countries, highlighting which markets face higher risks of cancellation.

**Rationale**:
A pie chart is well-suited for showing categorical proportions, giving a clear snapshot of which countries dominate cancellations.

**Reflection**:
- Motivation: To uncover the relative cancellation risk by country and identify the largest contributors.
- What worked well: The chart makes Mexico and Canada’s larger shares stand out immediately, while still allowing for visibility of smaller contributors.
- What didn’t work: With many countries in the “Other” slice, it oversimplifies smaller but potentially important risks
- Difference: Unlike time-based visuals, this is a static proportional breakdown, useful for overall distribution but limited in showing trends.


---

### Burak’s Sketches (6)

### Sketch 1 (A) & Sketch 2 (B) — Q3: Industries by EXIM Financing

![Sketch 1 - Burak](./sketches/burak_sketch1.jpg)

#### (A) Horizontal Bar Chart — Top 10 Industries by Total Financing
**Main Idea:** This visualization ranks the top 10 industries by total EXIM financing, enabling straightforward comparison of funding magnitude.  
**Rationale:** Bar charts effectively compare categories, and sorting by amount highlights dominance.  
**Reflection:**  
- Motivation: Identify the leading industries receiving the most support.  
- What worked well: Clear ranking, precise labeling, immediate insights.  
- What didn’t: Lacks temporal context.  
- Difference: Static ranking versus dynamic trend focus.

#### (B) Area Chart — Trend of EXIM Financing by Top 5 Industries (2006–2025)
**Main Idea:** Displays how financing for leading industries evolves over time.  
**Rationale:** Area charts show cumulative and comparative trends clearly.  
**Reflection:**  
- Motivation: Understand industry-level changes and event-driven fluctuations.  
- What worked well: Highlights long-term shifts and peak years.  
- What didn’t: Overlapping areas may obscure details.  
- Difference: Temporal focus versus categorical comparison.

---

### Sketch 3 (A) & Sketch 4 (B) — Q2: Ownership-Based Financing Trends

![Sketch 3 - Burak](./sketches/burak_sketch2.jpg)

#### (A) Line Chart — Trends in Authorized Amounts by Ownership Category (2006–2025)
**Main Idea:**  
This line chart tracks how EXIM financing has evolved over time for **Small Businesses**, **Women-Owned**, and **Minority-Owned** enterprises.  

**Rationale:**  
Line charts are ideal for visualizing temporal patterns. Here, the three ownership categories are plotted together to reveal how their financing trajectories differ and evolve over the years.  

**Reflection:**  
- **Motivation:** To understand which ownership categories have received consistent support over time, and to identify years of growth or decline.  
- **What worked well:** The trend comparison clearly shows **Small Business** dominance and highlights fluctuations in other categories.  
- **What didn’t work:** Overlapping lines can slightly reduce clarity; scaling differences make smaller categories less visually prominent.  
- **Differences from other sketches:** This one focuses on **temporal comparison**, not overall share — it tells the story of **change** rather than **composition**.

---

#### (B) Donut Chart — Share of Total Authorized Amount by Ownership Type
**Main Idea:**  
The donut chart visualizes the **overall share** of total EXIM financing distributed among Small Business, Women-Owned, and Minority-Owned categories.  

**Rationale:**  
A donut chart effectively communicates **proportions** at a glance. It complements the trend chart by summarizing cumulative distribution across all years.  

**Reflection:**  
- **Motivation:** To show how much each ownership group represents in the total financing pool.  
- **What worked well:** Visual simplicity and clear labeling help the viewer grasp proportions instantly.  
- **What didn’t work:** Lacks temporal detail. It only shows aggregate totals.  
- **Differences from other sketches:** This one summarizes **composition**, whereas the line chart shows **evolution** over time.

---

### Sketch 5 (A) & Sketch 6 (B) — Q5: Which NAICS/SIC Codes Receive the Largest Share of Financing?

![Sketch 5 - Burak](./sketches/burak_sketch3.jpg)

#### (A) Lollipop Chart — Top 8 NAICS Codes by Total Financing  
**Main Idea:**  
Displays the top 8 NAICS codes ranked by total EXIM financing. Each line and dot combination emphasizes relative magnitude in a clean and minimal style.  

**Rationale:**  
A lollipop chart provides a clear ranking like a bar chart but with reduced visual clutter. It draws attention to exact positions and comparisons among categories.  

**Reflection:**  
- **Motivation:** To rank and compare the top NAICS codes receiving EXIM financing in a simplified visual form.  
- **What worked well:** Minimalist design makes it easy to focus on ranking; clear axis labeling enhances readability.  
- **What didn’t work:** Exact values are not as visually intuitive as bars; limited contextual insight beyond ranking.  
- **Differences from other sketches:** Focuses solely on ranking with a clean, single-axis representation rather than proportions or shares.

---

#### (B) Bubble Chart — Financing Magnitude and Visual Weight  
**Main Idea:**  
Each NAICS/SIC code is represented by a bubble whose size reflects total financing. Color intensity further encodes magnitude, reinforcing visual hierarchy.  

**Rationale:**  
Bubble charts are effective at conveying **relative magnitude** and emphasizing concentration. They provide an engaging way to compare many categories at once.  

**Reflection:**  
- **Motivation:** To visualize how financing is distributed across NAICS codes, highlighting dominant sectors through bubble size and color gradient.  
- **What worked well:** Size and color together emphasize scale; intuitive for spotting outliers or dominant codes.  
- **What didn’t work:** Can be harder to compare precise values; overlapping bubbles might obscure details.  
- **Differences from other sketches:** This one adds a second visual encoding (size + color), shifting focus from strict ranking to **distribution and magnitude**.

---

## Reflection on Sketching Process  

Overall, sketching allowed us to experiment broadly and think beyond conventional charts. We treated sketches as an iterative logbook rather than polished results. Some ideas felt effective and expressive, while others showed limitations or confusion. Still, even less successful sketches expanded our design space and helped us refine better approaches for answering our domain questions.  


## Task 5: Summarizing


### Strengths
- The choropleth sketches were the most visually appealing. That and the heatmap chart showed a lot of contrast side by side with the other categories/attributes as there is a direct comparision with each other.
-   Variety of columns in our dataset gave us a lot of options for different types of graphs/charts/
-   Time-based vs. proportion-based contrasts allowed complementary insights.

  
**Mention originality**
- As a group of 3 we had a lot of various charts and graphs that were exactly what we needed for those specific questions. Treemaps, heatmaps, and choropleth maps expanded beyond easy choices, showing originality.


### Weaknesses
- Some repetition occurred with circular charts (pie/donut), which overlapped in purpose.
- Line charts with multiple categories risked clutter and overshadowing smaller groups.
- More advanced geospatial maps could have been explored to improve geographic clarity.

### Effectiveness in Answering Domain Questions
- Discuss effectiveness in answering Task 2 questions  
- Consider readability, complexity, expressiveness, scalability  

### Reflections
**- What kinds of design directions did you explore?**
We deliberately experimented with both time-based (e.g., line charts, area graphs) and composition-based (e.g., donut, heatmap, treemap) approaches. We also used comparative visualizations like bar graphs and distribution-focused designs (treemap, map-based charts). This variety helped us avoid relying on a single type of visualization.

**- What did you learn from trying different ideas?**
**Line charts** were most effective for showing temporal patterns, especially when analyzing financing trends across years. 
**Pie and donut** charts were strong for showing overall proportions, but they tended to oversimplify smaller categories. This limitation was partially solved with **treemaps**, which gave smaller contributors more visibility.
**Bar and line charts** were useful for direct comparisons across categories (e.g., approvals vs. cancellations by geography). They allowed clearer quantitative comparisons than circular charts.

**- How did your perspective on the questions shift as you sketched?  :**
As we iterated through this assignment, our perspective shifted: we realized the deeper story often lies in variability, not just the top few categories. For example, with ownership categories, abstraction helped us see that the smaller Women-Owned and Minority-Owned groups, while less dominant in totals, showed important long-term trends that would be lost if we only looked at the largest group.
  
**- Did you explore a wide range of visualization techniques, or rely on a small subset?**
Common techniques: line, bar, pie/donut
Less common techniques: treemap, scatterplot, stacked bars
This balance ensured accessibility for viewers while pushing into a variety of methods when needed.
  

**- Discuss relative strengths/weaknesses of process (what felt generative, what felt repetitive)**  
Some sketches felt generative, like the treemap, which gave us new insights about smaller contributors that pie charts obscured. Others, like pie/donut charts, felt repetitive because they told similar stories.

---

## Task 6: Collaboration Process

### Communication and sharing sketches


- We were communicating regularly over the two weeks that we were given for this project. We met both in person (on campus, during lab sessions and group study times) and through online group chats (WhatsApp/iMessage) to keep updates flowing. We met a few times in school after classes to discuss some ideas and split responsibilities. On other days when all of us weren't available to meet in person, we met on Zoom. Besides that, we texted and kept each other updated via online chats. We have a group chat where we discuss everything about this class. We share ideas, sketches, and drawings there too. Another approach is to upload something we are confident is great to GitHub, allowing others to review and edit it if needed. This combination allowed us to brainstorm ideas quickly, while still having dedicated time to work through details together.
 

### Division of Work


- We brainstormed together and individually. We came up with a couple of questions during our in-person meetings. And then we came up with the rest individually. We brainstormed on our own and wrote down all the questions in a document, and then eliminated the ones we didn't need. As for work division, it was fairly simple to split it because we each took responsibility for writing some tasks down in the README file after we got our ideas. Once each of us had written down our sections, we split the responsibility of making 16 visualizations. Each member took responsibility for designing at least two visualizations for one or more domain questions. After creating drafts, we came together to review and critique each other’s work. This rotation allowed everyone to contribute original ideas while also refining each other’s sketches. Each of us made 5-6 visualizations to complete a total of 16. 



### Challenges
- Some overlap in visualization choices (e.g., multiple circular charts) meant we had to carefully distinguish their roles. Bar charts/ line charts could've been used for so many questions, and it was easy to visualize the data that way, but we still tried to diversify our visualizations. Trying to figure out what visualizations work well for each question cost us some time. 
- Aligning schedules for in-person meetings was sometimes difficult, so we relied on online chats to bridge gaps. But as long as we did the work we assigned to ourselves, it was all good in the end.
- Balancing originality vs. readability was a recurring debate: some charts looked innovative but might confuse viewers unfamiliar with them.


### What Worked Well & Reflection

- Collaboration worked pretty well for our group. We were very cooperative and respectful of everyone's opinions and time. We got everything completed in a timely manner. Once we started working on our individual responsibilities, everything came together in the end. We came up with a variety of visualizations, including line charts, bar charts, a US map, a World map, a heat map, a tree map, and more. We tried to include some unique visualizations instead of repeating a few over and over again. 
- Having multiple perspectives helped avoid overlapping ideas. Each member brought a different style and visualization preference.
- Critiquing each other’s sketches improved clarity, especially when deciding if a chart was too complex for our audience.
- Our system of collaborating ensured everyone stayed aligned.
- Our design process was exploratory, collaborative, and iterative. The diversity of visualizations strengthened our answers to the domain questions, while group collaboration ensured multiple viewpoints were integrated into the final designs.


