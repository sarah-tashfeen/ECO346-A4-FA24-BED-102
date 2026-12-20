# ECO346-A4-FA24-BED-102

Focus district: Duki (dist_code 405), the 102nd district in pslm2019_district_codes.csv.
Language: Python (Google Colab). Code: code/analysis.ipynb. Figures: figures/.

## Question 1: District shares and the join

- Map units receiving a value: 126
- Districts with fewer than 50 households: 7
- Districts with a share of exactly zero: 43

## Question 2: When quantiles break down

 Five-class quantile breaks: 0.00, 0.77, 3.62, 9.57, 37.68 (class sizes 43, 8, 25, 25, 25)
What goes wrong and why: 43 of 126 districts (34%) are exactly zero, so the first break is 0 and one class swallows all of them. The classes end up unequal (43, 8, 25, 25, 25), and the second class is tiny. Quantile breaks assume values are spread out, and ties at zero break that.
Own classification breaks: zero as its own class, then 2, 5, 12, 38 (class sizes 43, 21, 17, 25, 20)
Fisher-Jenks breaks: 2.75, 8.39, 15.84, 25.89, 37.68 (class sizes 71, 28, 16, 6, 5)
Figure: figures/fig_q2_maps.svg

Defence of my classification:

Zero has its own class on my map because 43 of 126 districts have no foreign remittances, and having none is different from having a little. Fisher-Jenks groups these districts with values up to 2.7%, making 71 districts appear in the same colour, so most of the country looks similar. My breaks (2, 5, 12) are simple numbers that readers can easily remember, and the positive classes are reasonably balanced. Fisher-Jenks breaks are based only on this dataset.

## Question 3: Province against district

Weighted provincial shares: Khyber Pakhtunkhwa 12.7%, Punjab (with Islamabad) 5.6%, Sindh 0.3%, Balochistan 0.4%
Figure: figures/fig_q3.svg (common colour scale)

What the province map hides:

The province map does not show the differences between districts within each province. Punjab's 5.6% looks moderate across the province, but its districts range from 0.5% to 29.1%, so Gujrat's 29.1% is not shown accurately. Khyber Pakhtunkhwa's 12.7% includes districts ranging from 1.8% to 37.7%. In Sindh, 21 of 29 districts, and in Balochistan, 22 of 28 districts report zero, but the average values hide these differences. It also does not show the five Balochistan districts.

## Question 4: Focus district

Duki: share 0.0%, 37 households, Fisher-Jenks class 1
Does a zero mean nobody there receives money from abroad?
No. It means none of the 37 sampled households reported it. With only 37 households, even if 5% really received money, a zero would happen about 15% of the time. Duki is also under 50 households, so its zero is weak evidence.

## Question 5: Critique and redesign

Three weaknesses of my Fisher-Jenks map:
(1) Classification: class 1 holds 71 of 126 districts including all 43 zeros. (2) Sample sizes: 7 districts have under 50 households but look as certain as the rest. (3) The grey unsurveyed areas and big districts that dominate the map. Say which is most serious (sample size) and why.

Redesign: figures/fig_q5_funnel.svg (a funnel plot of share against number of households)

The funnel plot shows each district's share compared with its number of households, along with a band showing the range expected by chance if every district had the national average of 5%. It shows something the map cannot: all seven districts with fewer than 50 households report zero, and their values fall within the band, so their zeros cannot be clearly distinguished from the national average. It also shows that the large differences are real because districts such as Hangu (37.7%) and Gujrat (29.1%) fall far above the band. However, it does not show geography. We cannot see where districts receiving remittances are located or how they are grouped in the north. The band is also approximate because it does not consider survey weights and clustering.
