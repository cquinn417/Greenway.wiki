# Metrics Description - HEART Framework

The **HEART** framework is a set of metrics designed to measure user experience (UX) and the overall success of a product. Introduced by Google, it provides structure and clarity for evaluating both qualitative and quantitative aspects of product usage. The framework focuses on five key areas: **Happiness**, **Engagement**, **Adoption**, **Retention**, and **Task Success**.

## **Happiness**  
Measures user satisfaction, attitudes, and perceived value of the product.

### Key Metrics:
- **Net Promoter Score (NPS):** How likely users are to recommend the app to others.  
- **Customer Satisfaction (CSAT):** How satisfied users are with their overall experience.

### Metrics Collection:
- **NPS:** Collected through a survey after users sign in, asking them to rate their likelihood of recommending the app on a scale of 0 to 10. The score is calculated by subtracting the percentage of detractors from the percentage of promoters.
- **CSAT:** Collected via a survey where users rate their experience on a scale from 1 to 5. The score is calculated by dividing the number of satisfied users by the total responses and multiplying by 100.

## **Engagement**  
Measures how frequently and intensely users interact with the product.

### Key Metrics:
- **Daily Active Users (DAU):** The number of unique users who interact with the app daily.

### Metrics Collection:
- **DAU:** Collected via Firebase Authentication under the usage tab, which displays daily active users.

## **Adoption**  
Tracks how many new users start using the product or specific features.

### Key Metrics:
- **Registration Rate:** The percentage of users who complete the registration process compared to those who visit the registration page.
- **Click-through Rate (CTR):** The percentage of users who click through the app's goal-setting pages (the "Golden Path").

### Metrics Collection:
- **Registration Rate:** Collected via Google Analytics.
- **CTR:** Collected using custom events to measure clicks on the goal-setting pages.

## **Retention**  
Measures how well the product keeps users over time.

### Key Metrics:
- **Retention Rate (e.g., Day 1, Day 7, and Day 30):** The percentage of users who continue to use the app over a specified period.
- **Time from Last Login:** The time elapsed since a user's last login, helping to track user engagement frequency.

### Metrics Collection:
- **Retention Rate:** Collected via Firebase Analytics.
- **Time from Last Login:** Measured through Firebase.

## **Task Success**  
Measures how well users are able to complete tasks and achieve their goals.

### Key Metrics:
- **Goal Completion Rate:** The percentage of users who successfully complete their goals within the app.

### Metrics Collection:
- **Goal Completion Rate:** Collected via custom events set up in Firebase Analytics.
