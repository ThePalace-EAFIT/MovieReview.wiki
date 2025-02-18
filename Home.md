Welcome to the MovieReview wiki!

* **PRODUCT VISION**

Is a **web application** for **people who consume and share news online** who **have to identify if a news article is false or misleading before sharing it**.
It is called **ClearNews** and is a **web application** that **analyzes news content using AI to detect misinformation and provide a credibility score with explanations**.
Unlike **manually fact-checking or relying on unreliable sources**, our **web application offers an instant, AI-driven verification process, making fact-checking faster, easier, and more reliable**.

* **PRODUCT VISION BOARD**

![image](https://github.com/user-attachments/assets/9b962f61-e569-416a-8e01-0a69925d5b56)

***

* **DOMAIN MODEL**

**Entities:**
- User: Represents the users who consult news on the platform.
- News: Represents the news that will be analyzed.
- Analysis: Represents the result of the analysis of a news item performed by the AI.
- Source: Represents the source of the news (website, media, etc.).


**Attributes:**
- User: Username, Password, Email
- News: Headline, Body, Date, URL
- Analysis: Credibility score, Explanation, Date, AIConfidence (confidence level of the analysis)
- Source: Name, URL, CredibilityScore

**Relationships:**

- User-News:
  - A user can enter multiple news items to verify.
  - A news item can be queried by multiple users.

- News-Analysis:
  - A news item has a single analysis associated with it.
  - An analysis pertains to a single news item.

- News-Source:
  - A news item comes from a single source.
  - A source may have multiple news items associated with it.

**Business Rules:**

- A user must be logged in to access the history of analyzed news stories.
- Each analyzed news item gets a credibility score based on its content and source.
- News with low credibility must display a warning before being shared.
- Users can view the detailed analysis of each news item.
- News sources have a credibility score based on their publication history

**ER Diagram**
![Domain Model (Clear News)](https://github.com/user-attachments/assets/a8c4aec6-8547-4abf-b50c-ef9db1065b1f)

