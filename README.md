# Pizza Sales Analysis (SQL)

SQL project that answers common sales questions for a pizza restaurant: how many orders, how much revenue, which pizzas sell best, and when people order.

## Data
Four tables in a MySQL database (`projectpizza`):

| Table | What it holds |
|---|---|
| `orders` | one row per order: order_id, order_date, order_time |
| `order_details` | items in each order: order_details_id, order_id, pizza_id, quantity |
| `pizzas` | pizza_id, size, price, link to pizza type |
| `pizza_types` | name, category, ingredients |


## Questions answered
1. Total number of orders placed
2. Total revenue from pizza sales
3. Highest-priced pizza
4. Most common pizza size ordered
5. Top 5 most ordered pizza types, with quantities
6. Total quantity ordered per pizza category
7. Distribution of orders by hour of the day

## SQL skills used
Joins across 2 to 3 tables, SUM and COUNT, GROUP BY, ORDER BY with LIMIT, HOUR() for time analysis, aliases.

## Files
- `queries.sql`: all queries with comments

## Next steps
- Add revenue by month and by category
- Use window functions to rank pizzas within each category
- Build a Power BI dashboard on the same data
