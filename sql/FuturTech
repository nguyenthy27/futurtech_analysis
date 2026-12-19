/* 
----------------------------------
SQL Project - FuturTech Analysis 
----------------------------------
*/

-- 1. What were the order counts, sales, and AOV for Macbooks sold in North America for each quarter across all years? 
-- Dimension: product_name, region, purchase_ts 
-- Metrics: COUNT(order_id), SUM(usd_price), AVG(usd_price)
-- Tables: order, customers, geo_lookup 
-- Filter: WHERE lower(product_name) like '%macbook%' AND region = 'NA'
-- Save the table as CTE quarterly_performance 
-- Readability: round to 2 decimals, order by 1 desc
WITH quarterly_performance AS (
  SELECT date_trunc(orders.purchase_ts, quarter) AS purchase_quarter,
        COUNT(*) AS order_counts,
        ROUND(SUM(orders.usd_price),2) AS total_sales, 
        ROUND(AVG(orders.usd_price),2) AS average_order_value
  FROM core.orders 
  LEFT JOIN core.customers
    ON orders.customer_id = customers.id
  LEFT JOIN core.geo_lookup 
    ON customers.country_code = geo_lookup.country_code
  WHERE lower(orders.product_name) like '%macbook%'
  AND geo_lookup.region = 'NA'
  GROUP BY 1
  ORDER BY 1 desc) 

-- What is the average quarterly order count and total sales for Macbooks sold in North America? 
SELECT AVG(order_counts) AS average_order_counts, 
       ROUND(AVG(total_sales),2) AS average_total_sales
FROM quarterly_performance;
-->> For North America Macbooks, on average of 122,875 units sold per quarter and $196K in dollar sales per quarter

-- 2) For products purchased in 2022 on the website or products purchased on mobile in any year, which region has the average highest time to deliver? 
-- Tables; order_status, orders, customers, geo_lookup 
-- dimensions: purchase_platform, region 
-- metrics: purchase_ts,delivery_ts 
-- Filter: where purchases in 2022 on website or on mobile anytime
-- Return AVG(date_diff(delivery_ts, ship_ts)) for each region 

-- core.order_status: ship_ts, delivery_ts 
-- core.geo_lookup: region 
-- core.orders: purchase_platform 
-- core.customer has country_code to merge with geo_lookup on country_code and orders on customers.id =  orders.customer_id 
SELECT geo_lookup.region,
       AVG(date_diff(order_status.delivery_ts, order_status.ship_ts,day)) AS time_to_deliver
FROM core.order_status 
LEFT JOIN core.orders 
  ON order_status.order_id = orders.id 
LEFT JOIN core.customers 
  ON customers.id = orders.customer_id
LEFT JOIN core.geo_lookup 
  ON geo_lookup.country_code = customers.country_code
WHERE (extract(year from orders.purchase_ts) = 2022 and orders.purchase_platform = 'website') -- website purchases in 2022 
OR orders.purchase_platform = 'mobile app' -- mobile purchases in any year.
GROUP BY 1
ORDER BY 2 DESC;
--> EMEA has the highest avg time to deliver at 5.52 days 

--Rewrite this query for website purchases made in 2022 or Samsung purchases made in 2021, expressing time to deliver in weeks instead of days.
-- website purchase in 2022 or SamSung purchases made in 2021 
-- time_diff(delivery_ts, purchase_ts, week) AS time_to_deliver
SELECT geo_lookup.region,
       AVG(date_diff(order_status.delivery_ts, order_status.purchase_ts,week)) AS time_to_deliver
FROM core.order_status 
LEFT JOIN core.orders 
  ON order_status.order_id = orders.id 
LEFT JOIN core.customers 
  ON customers.id = orders.customer_id
LEFT JOIN core.geo_lookup 
  ON geo_lookup.country_code = customers.country_code
WHERE (extract(year from orders.purchase_ts) = 2022 and orders.purchase_platform = 'website') -- website purchases in 2022 
OR (extract(year from orders.purchase_ts) = 2021 and lower(orders.product_name) like '%samsung%')
GROUP BY 1
ORDER BY 2 DESC;

-- 3) What was the refund rate and refund count for each product overall? 
-- core.orders: product_name 
-- core.order_status: refund_ts
-- I will join orders table with order_status table on orders.id = order_status.order_id 
-- I'll create helper column using case when statement to code 1 for refunds, 0 if not a refund 
-- Then I will take the sum of this for the refund count and average it for the refund rate 
-- I'll order for highest refund rates first, so we can see those products first 
-- Also i will clean the column name: from 27in"" 4k gaming monitor to 27in 4K gaming monitor
SELECT CASE WHEN orders.product_name = '27in"" 4k gaming monitor' THEN '27in 4K gaming monitor' ELSE orders.product_name END AS product_name,
       ROUND(AVG(CASE WHEN order_status.refund_ts IS NOT NULL THEN 1 ELSE 0 END),2) AS refund_rate, 
       SUM(CASE WHEN order_status.refund_ts IS NOT NULL THEN 1 ELSE 0 END) AS refund_count
FROM core.orders 
LEFT JOIN core.order_status 
  ON orders.id = order_status.order_id
GROUP BY 1
ORDER BY 2 DESC;

-- What was the refund rate and refund count for each product per year? How would you interpret these rates in English?
-- “For orders purchased in this year, X% of them eventually got refunded.”
SELECT CASE WHEN orders.product_name = '27in"" 4k gaming monitor' THEN '27in 4K gaming monitor' ELSE orders.product_name END AS product_name,
      extract(year from orders.purchase_ts) AS year,
       ROUND(AVG(CASE WHEN order_status.refund_ts IS NOT NULL THEN 1 ELSE 0 END),2) AS refund_rate, 
       SUM(CASE WHEN order_status.refund_ts IS NOT NULL THEN 1 ELSE 0 END) AS refund_count
FROM core.orders 
LEFT JOIN core.order_status 
  ON orders.id = order_status.order_id
GROUP BY 1,2
ORDER BY 3 DESC;

-- 4. Within each region, what is the most popular product?
-- Clarify: Do we want to define popular product as the product with highest order count? 
-- dimension: region 
-- metrics: COUNT(order_id)

-- I will left join core.orders table with core.customers on orders.customer_id = customers.id 
-- then I will left join geo_lookup table on customers.country_code = geo_lookup.country_code
-- I will group by region 
WITH order_counts_by_region AS (
  SELECT geo_lookup.region,
            case when product_name = '27in"" 4k gaming monitor' then '27in 4K gaming monitor' else product_name end as product_clean,
         COUNT(distinct orders.id) AS total_orders
  FROM core.orders
  LEFT JOIN core.customers
    ON orders.customer_id = customers.id 
  LEFT JOIN core.geo_lookup
    ON customers.country_code = geo_lookup.country_code 
  GROUP BY 1,2) 

SELECT *, 
       rank() over(partition by region order by total_orders DESC) AS rank
FROM order_counts_by_region
QUALIFY rank() over(partition by region order by total_orders DESC) = 1;

-- 5) How does the time to make a purchase differ between loyalty customers vs. non-loyalty customers? 
-- Clarify: Can I assume time to purchase should be the days or months between purchase timestamp and customer created timestamp

-- columns: loyalty_program, purchase_ts, created_on
-- core.customers: loyalty_program, created_on 
-- core.orders: id, purchase_ts, 
SELECT customers.loyalty_program, 
      round(avg(date_diff(orders.purchase_ts, customers.created_on,day)),1) AS days_to_purchase,
      round(avg(date_diff(orders.purchase_ts, customers.created_on, month)),1) AS months_to_purchase
FROM core.customers 
LEFT JOIN core.orders
  ON customers.id = orders.customer_id
LEFT JOIN core.order_status
  ON orders.id = order_status.order_id
GROUP BY 1;

-- Update this query to split the time to purchase per loyalty program, per purchase platform. Return the number of records to benchmark the severity of nulls.
SELECT orders.purchase_platform,
       customers.loyalty_program, 
       round(avg(date_diff(orders.purchase_ts, customers.created_on,day)),1) AS days_to_purchase,
       round(avg(date_diff(orders.purchase_ts, customers.created_on, month)),1) AS months_to_purchase,
       count(*) AS row_count
FROM core.customers 
LEFT JOIN core.orders
  ON customers.id = orders.customer_id
LEFT JOIN core.order_status
  ON orders.id = order_status.order_id
GROUP BY 1,2;

WITH quarterly_metrics as (
  SELECT DATE_TRUNC(orders.purchase_ts, quarter) AS purchase_quarter,
    COUNT(DISTINCT orders.id) AS order_count,
    round(sum(orders.usd_price),2) AS total_sales
  FROM core.orders
  LEFT JOIN core.customers
    ON orders.customer_id = customers.id
  LEFT JOIN core.geo_lookup 
    ON customers.country_code = geo_lookup.country_code
  WHERE LOWER(orders.product_name) LIKE '%macbook%'
    AND region = 'NA'
  GROUP BY 1
  ORDER BY 1 DESC)

SELECt AVG(order_count) AS avg_quarter_orderes,
  AVG(total_sales) AS avg_quarter_sales
FROM quarterly_metrics;
 

