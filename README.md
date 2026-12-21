<p align="center">
  <img src="./banner.svg" width="100%" alt="Divyanshu Dubey • Python Developer • Data Science • Applied AI">
</p>

<h3 align="center">B.Tech CSE (Data Science) &nbsp;·&nbsp; NIET, Greater Noida &nbsp;·&nbsp; Class of 2027</h3>

<p align="center">
  Open to internships and graduate roles in software engineering and data science.
</p>

<p align="center">
  <a href="https://github.com/DivDubtech"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-19324B?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://www.linkedin.com/in/divyanshudubey579/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-19324B?style=for-the-badge"></a>
  <a href="https://divdubtech.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-19324B?style=for-the-badge&amp;logo=vercel&amp;logoColor=white"></a>
  <a href="https://github.com/DivDubtech/DivDubtech/blob/main/Divyanshu_resume_v1%20(2).pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-0C726A?style=for-the-badge&amp;logo=readdotcv&amp;logoColor=white"></a>
  <a href="mailto:DDskn0825@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-19324B?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"></a>
</p>

## ✦ About me

I build Python and SQL tools for people who want answers from their data. My favorite part is figuring out where an answer could go wrong. A query can run perfectly and still give you the wrong sales figures if it uses today’s prices for last year’s orders.

## ✦ Selected projects

### [QueryGenie](https://github.com/DivDubtech/QueryGenie) &nbsp;·&nbsp; Ask a database in plain English

`Next.js` `SQLite` `Groq API`

Type a question like **“Which product categories earned the most revenue?”** and see the generated SQL alongside the results. I built a validation step that checks the tables, restricts queries to a single `SELECT` and limits the number of rows returned.

[**Live demo ↗**](https://querygeniee.vercel.app/) &nbsp; · &nbsp; [Source code](https://github.com/DivDubtech/QueryGenie) &nbsp; · &nbsp; [Sample schema](https://github.com/DivDubtech/QueryGenie/blob/master/database/schema.sql)

<details>
<summary><strong>See the SQL and why the price column matters</strong></summary>

```sql
SELECT p.category, SUM(i.quantity * i.unit_price) AS revenue
FROM order_items AS i
JOIN products AS p ON p.product_id = i.product_id
JOIN orders AS o ON o.order_id = i.order_id
WHERE o.status = 'completed'
GROUP BY p.category
ORDER BY revenue DESC;
```

I use the price recorded on each order item and count only completed orders. A later change to the catalog price won’t change historical revenue.

</details>

### [StockSense](https://github.com/DivDubtech/python-test) &nbsp;·&nbsp; Time-series analysis

`Python` `pandas` `scikit-learn` `Bokeh`

I used 4-, 16- and 52-week moving averages to predict the next closing price. The [training pipeline](https://github.com/DivDubtech/python-test/blob/master/models.py) fits a linear baseline and tunes LassoLars on chronological splits. A Bokeh dashboard shows predictions alongside actual prices.

### [Fake News Detection](https://github.com/DivDubtech/FakeNewsDetection) &nbsp;·&nbsp; Text classification

`Python` `scikit-learn` `Streamlit`

This Streamlit app classifies news articles using TF-IDF features and a calibrated classifier. It shows a confidence score and highlights the words that influenced the prediction.

[Training code](https://github.com/DivDubtech/FakeNewsDetection/blob/master/train_model.py) &nbsp; · &nbsp; Forked from [thisispit/FakeNewsDetection](https://github.com/thisispit/FakeNewsDetection)

## ✦ Technical stack

| Area | Technologies |
| :--- | :--- |
| Languages & databases | Python · SQL · SQLite · MySQL |
| Data science | pandas · NumPy · scikit-learn · Bokeh |
| Web & APIs | Flask · REST APIs · Next.js · React · Streamlit |
| Tools & deployment | Git · GitHub Actions · Vercel |

## ✦ Current focus

I’m exploring how to test AI-generated SQL. I want to know whether a query answers the intended question, even when several different queries run without errors.

[![View my GitHub contribution graph](./activity.svg)](https://github.com/DivDubtech#js-contribution-activity-description)

<p align="center">
  <a href="https://github.com/DivDubtech?tab=repositories">All repositories</a> &nbsp; · &nbsp;
  <a href="https://github.com/DivDubtech#js-contribution-activity">Recent activity</a> &nbsp; · &nbsp;
  <a href="mailto:DDskn0825@gmail.com">DDskn0825@gmail.com</a>
</p>
