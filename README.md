# Offproject
WITH SelectedCustomerDetails AS (
    -- Step 1: Get LOB and State of the selected customer
    SELECT 
        customer,
        level_of_business AS lob,
        state
    FROM customer_data
    WHERE customer = @SelectedCustomer
),

FilteredCustomers AS (
    -- Step 2: Get all other customers having same LOB and State
    SELECT 
        c.customer,
        c.policy,
        c.key,
        c.key_description,
        c.level_of_business,
        c.state
    FROM customer_data c
    JOIN SelectedCustomerDetails s
        ON c.level_of_business = s.lob
        AND c.state = s.state
    WHERE c.customer <> s.customer
)

-- Step 3: Final result
SELECT 
    policy,
    key,
    key_description,
    level_of_business,
    state
FROM FilteredCustomers; I used this logic in the power bi. But now I need to check the matrix or table in the hive query. Please understand the logic from the code. I have a table with the all columns , then I created a separate table with customer , lob, state, key ,overall(created), lobstate(created-combined both columns).I used a cte logic like joing ing the 4 columns lob, state, lobstate, overall. But I use this in slicer. So In checking in hive query ,only one column is joined is enough. Then I retrieve the other column in the table visual like policy, topic, key, key description, mkey from the main table where these columns belong to all other customer except the customer selected in the selected customer slicer.then I need other 3 columns like y/n, cust count, adpcust. Condition:
Y/n column: key present in the table visual (from all the customer expect the selected customer) is present in the selectedcustomer table key- y, else n.
Cust count: distinctcount of all customer expect the slectedcustomer.
Adpcust: cust count/count level
(Count level=count of customer in that particular 4columns chosen for querying:lob/lobstate/overall/state). Give hive query
WITH selected_customer AS (
-- Step 1: Get the selected customer details
SELECT 
    customer,
    level_of_business AS lob,
    state,
    CONCAT(level_of_business,'_',state) AS lobstate,
    'overall' AS overall
FROM customer_data
WHERE customer = '${selected_customer}'
),

filtered_customers AS (
-- Step 2: Customers in same segment but excluding selected customer
SELECT 
    c.customer,
    c.policy,
    c.topic,
    c.key,
    c.key_description,
    c.mkey,
    c.level_of_business,
    c.state,
    CONCAT(c.level_of_business,'_',c.state) AS lobstate
FROM customer_data c
JOIN selected_customer s
    ON c.level_of_business = s.lob      -- change this join if testing state/lobstate/overall
WHERE c.customer <> s.customer
),

selected_customer_keys AS (
-- Step 3: Keys belonging to selected customer
SELECT DISTINCT key
FROM customer_data
WHERE customer = '${selected_customer}'
),

cust_count_calc AS (
-- Step 4: Distinct customer count excluding selected customer
SELECT 
    key,
    COUNT(DISTINCT customer) AS cust_count
FROM filtered_customers
GROUP BY key
),

count_level_calc AS (
-- Step 5: Total customers in that LOB/State/LobState group
SELECT 
    COUNT(DISTINCT customer) AS count_level
FROM customer_data c
JOIN selected_customer s
    ON c.level_of_business = s.lob
)

-- Final Result
SELECT 
    f.policy,
    f.topic,
    f.key,
    f.key_description,
    f.mkey,

    CASE 
        WHEN sk.key IS NOT NULL THEN 'Y'
        ELSE 'N'
    END AS yn,

    cc.cust_count,

    cc.cust_count / cl.count_level AS adpcust

FROM filtered_customers f
LEFT JOIN selected_customer_keys sk
       ON f.key = sk.key
LEFT JOIN cust_count_calc cc
       ON f.key = cc.key
CROSS JOIN count_level_calc cl

GROUP BY 
    f.policy,
    f.topic,
    f.key,
    f.key_description,
    f.mkey,
    sk.key,
    cc.cust_count,
    cl.count_level;
