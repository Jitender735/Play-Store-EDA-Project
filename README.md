**Play-Store-EDA-Project**

**Problem Statement**
The goal of this project is to understand what makes an app successful in the crowded Google Play Store. By looking at thousands of apps and user reviews, we wanted to find out if factors like price, size, and updates actually change how many people download an app or how much they like it.
The first step was cleaning the data to make it reliable. We fixed "broken" information, such as an app that accidentally had a rating of 19 (when the max is 5), and made sure all app sizes were measured in the same way. We also removed thousands of duplicate reviews to ensure that one person’s opinion didn't count ten times by mistake.
When we looked at the market, we found that most people only download apps that have a rating between 4.0 and 4.7. We also discovered that while most apps are free, users are very sensitive to cost; once an app costs more than $5, almost nobody downloads it. Interestingly, having a large app size (like a high-quality game) doesn't stop people from giving it a good rating, as long as the app works well.
By reading through user reviews, we found that about 64% of people are happy with their apps. However, in popular categories like Games, users are much more likely to leave angry reviews if they find a technical bug. This shows that while a star rating is a good "quick look," reading the actual comments is the only way to find out if an app has hidden problems.
The big takeaway for businesses is to look for "niches"—categories like Parenting or Events that aren't as crowded as Games. Apps that are updated frequently tend to stay popular, while apps that are ignored by their developers quickly lose users. To succeed, a developer should focus on getting positive reviews, keep their price low, and constantly update their app to keep users happy.

**Technologies Used**
(Python, Pandas, Seaborn, Matplotlib).

**Key Findings**
The data cleaning phase focused on structural integrity, specifically removing the "Rating 19" outlier and standardizing app sizes into a consistent Megabyte format. By stripping non-numeric characters from the installs and price columns, the dataset was transformed from a fragmented collection into a clean, computable foundation for analysis.
Market findings revealed that while the store is saturated with Family and Game apps, the highest install volumes occur in the Communication and Social categories. A clear "success baseline" emerged, showing that top-tier apps typically maintain ratings between 4.0 and 4.7, while paid applications face a significant drop in adoption once prices exceed a $5.00 threshold.
Sentiment analysis showed that 64% of reviews are positive, though high-engagement categories like Games often attract more vocal criticism regarding technical stability. Merging review sentiments with app metadata proved that while star ratings offer a quick snapshot, user polarity provides a deeper understanding of specific pain points like update frequency.
The project concludes that businesses should target under-saturated niches like Parenting or Events to reduce acquisition costs and improve organic visibility. Furthermore, the strong correlation between update frequency and sustained engagement suggests that constant maintenance and review-building strategies are essential for surviving the competitive dynamics of the Play Store.
