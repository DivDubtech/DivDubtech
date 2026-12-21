<h1 align="center">Hi, I’m Divyanshu Dubey 👋</h1>

<p align="center">
  <strong>Data Science · Backend Development · Applied AI</strong><br>
  <a href="https://divdubtech.github.io/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://querygeniee.vercel.app/">Try QueryGenie</a> &nbsp;·&nbsp;
  <a href="https://github.com/DivDubtech?tab=repositories">All repositories</a>
</p>

I’m studying Computer Science and Engineering (Data Science) at **NIET, Greater Noida**, graduating in **2027**. I build tools that help people explore data, from asking questions in plain English to comparing a model’s predictions with real outcomes.

## [QueryGenie](https://github.com/DivDubtech/QueryGenie) · From English to SQL

I built QueryGenie so anyone can ask a question about a database, inspect the SQL and see the results in a table. It checks each generated query before running it and allows only a single `SELECT` statement.

> Which product categories brought in the most revenue from completed orders?

Here’s how I’d answer that using the [sample database](https://github.com/DivDubtech/QueryGenie/blob/master/database/schema.sql).

```sql
SELECT p.category, SUM(i.quantity * i.unit_price) AS revenue
FROM order_items AS i
JOIN products AS p ON p.product_id = i.product_id
JOIN orders AS o ON o.order_id = i.order_id
WHERE o.status = 'completed'
GROUP BY p.category
ORDER BY revenue DESC;
```

The price comes from each order item. That keeps past revenue accurate even when the product’s current price changes.

## More projects

| Project | What it does |
| :--- | :--- |
| [StockSense](https://github.com/DivDubtech/python-test) | Compares regression models on historical stock data using time-based validation and plots predictions in a Bokeh dashboard. |
| [Movie recommender](https://github.com/DivDubtech/Movie-recomendation-YBI-) | Finds similar films by comparing genres, keywords, cast and directors with TF-IDF and cosine similarity. |
| [Personal portfolio](https://github.com/DivDubtech/DivDubtech.github.io) | Showcases my projects and education in a responsive Next.js site with light and dark themes. |

## Tools I use

- **Data and ML** · Python, pandas, NumPy, scikit-learn, Bokeh
- **Databases and APIs** · SQL, SQLite, MySQL, Flask
- **Web and deployment** · Next.js, React, Git, GitHub Actions, Vercel
