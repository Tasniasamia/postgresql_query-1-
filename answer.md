-- task-1
SELECT title,price FROM books ORDER BY price asc;

-- task-2
SELECT DISTINCT country FROM customers;

-- task-3
SELECT title FROM books WHERE title ILIKE 'THE%';

--task-4
SELECT first_name AS "customer_first_name" FROM customers;

-- task-5
SELECT * FROM books WHERE genre ILIKE 'Fantasy';

-- task-6
SELECT COUNT(*) AS "total_orders" FROM orders;

-- task-7
SELECT AVG(price) AS "average price of books",genre FROM books GROUP BY genre HAVING AVG(price)>14;

-- task-8
SELECT * FROM customers WHERE email ILIKE '%com' AND country IN('UK','USA');

-- task-9
SELECT UPPER(CONCAT(first_name,' ',last_name)) as "full name",email, LOWER(city) as "city" FROM customers WHERE country IN('UK','USA');

-- task-10
-- Find the total revenue, average order amount, maximum order amount, and
-- minimum order amount from all orders placed in June 2023.
SELECT SUM(total_amount) AS "total revenue",AVG(total_amount) AS "average order amount",MAX(total_amount) AS "maximum order amount",MIN(total_amount) AS "minimum order amount" ,COUNT(order_id) FROM orders WHERE order_date BETWEEN '2023-06-01' AND '2023-06-30';
