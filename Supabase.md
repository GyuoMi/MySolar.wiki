# Schema
---
## USER_TBL - should store all user details

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| USER_ID | INT AUTO_INCREMENT | Unique identifier for each user |
| USER_NAME | VARCHAR(100)  | Name of the user type   
| SYSTEM_ID| INT | Foreign key to identify Solar System Type in SYSTEMS_TBL |
| USER_PASSWORD | VARCHAR(255) | User's password (temporary) |
|USER_ADDRESS | VARCHAR(100) | Should store coordinates that the user will select via some Google Maps interface (option should only be selectable for manual users)|

---
## DEVICE_TBL - list of selectable devices/appliances for manual users

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| DEVICE_ID | INT AUTO_INCREMENT | Unique identifier for each device |
| DEVICE_NAME | VARCHAR(100) | Name of device |
|DEVICE_USAGE| BOOLEAN | Either CONSUMER (0/False) or PRODUCER (1/True)|
| DEVICE_WATTAGE | FLOAT(25) | On setup user will choose device and enter their own devices wattage |
| DEVICE_VOLTAGE | FLOAT(25) | Same as DEVICE_WATTAGE |
|DEVICE_NORMAL|BOOLEAN|Boolean for running solar (0/False) normally or off the grid (1/True) |
|DEVICE_LOADSHEDDING|BOOLEAN|Boolean for running during loadshedding (1/True) or not (0/False)|
---
## SYSTEMS_TBL - list of Solar system monitoring tools the app is compatible with

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| SYSTEM_ID | INT AUTO_INCREMENT | Unique identifier for each system |
| SYSTEM_NAME | VARCHAR(100) | Name of system |

---
## SETUP_TBL - only applicable to users with Manual system

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| SETUP_ID | INT | Unique identifier for each custom device setup |
| USER_ID | INT | Part of a composite key to be paired with |
| DEVICE_ID | INT | Other composite key that should show what device the user has |



---
## MANUAL_USER_SYSTEM_TBL - will store a manual user's configuration
---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| USER_ID | INT | Foreign key to identify user|
| MANUAL_NAME | VARCHAR(100) | A user input name for their system |
| MANUAL_CAPACITY| INT | Inverter capacity in mAh |
| MANUAL_MAX_PRODUCTION | FLOAT(25) | Daily total produced by Solar panels (FLOAT(25) becomes DOUBLE())|
|MANUAL_COUNT| INT| Number of solar panels|
|MANUAL_DAILY_USAGE| FLOAT(25) | Daily usage of system |

---
## RECORDS_TBL - should store all manual user's readings that they will need to input hourly

---

| COLUMN NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| RECORDS_ID | INT AUTO_INCREMENT | Unique identifier for each record |
| RECORDS_TIME | VARCHAR(255) | Time of reading |
| USER_ID | INT | Foreign key from USER_TBL |
| DEVICE_ID | INT | Foreign key from DEVICE_TBL|
|RECORDS_MINUTES| FLOAT(25) | Time device was used|


# Supabase server side functions
These detail the various functions that have been written on our Supabase database to do more complex calculations for the tracking, devices and home page(+stats). These would otherwise cause much hang in app, as such they are calculated externally.
## calculate_all_time_totals
```sql
CREATE OR REPLACE FUNCTION calculate_all_time_totals(id INT)
RETURNS JSON AS $$
DECLARE
    total_production FLOAT;
    total_grid FLOAT;
    total_solar FLOAT;
    total_usage FLOAT;
BEGIN
    -- Calculate total_production in kW hours based on records_tbl
    SELECT SUM(device_tbl.device_wattage * records_tbl.records_minutes / 60)
    INTO total_production
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND device_tbl.device_usage = true;

    -- Calculate total_grid and total_solar based on device_tbl
    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = true
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_grid
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id;

    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = false
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_solar
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id;

    -- Insert the calculated values into the "totals_tbl" table
    INSERT INTO totals_tbl (user_id, total_usage, total_production, total_grid, total_solar)
    VALUES (id, total_grid + total_solar, total_production, total_grid, total_solar);

    -- Return the calculated values as a JSON object
    RETURN json_build_object(
        'total_production', total_production,
        'total_grid', total_grid,
        'total_solar', total_solar,
        'total_usage', total_grid + total_solar
    );
END;
$$ LANGUAGE plpgsql;
```
## calculate_monthly_totals
```sql
CREATE OR REPLACE FUNCTION calculate_monthly_totals(id INT)
RETURNS JSON AS $$
DECLARE
    total_production FLOAT;
    total_grid FLOAT;
    total_solar FLOAT;
    total_usage FLOAT;
BEGIN
    -- Calculate total_production in kW hours for the past 30 days based on records_tbl
    SELECT SUM(device_tbl.device_wattage * records_tbl.records_minutes / 60)
    INTO total_production
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND 
          TO_TIMESTAMP(records_tbl.records_time, 'YYYY-MM-DD HH24:MI:SS') >= NOW() - INTERVAL '30 days' AND 
          device_tbl.device_usage = true;

    -- Calculate total_grid and total_solar for the past 30 days based on device_tbl
    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = true
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_grid
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND 
          TO_TIMESTAMP(records_tbl.records_time, 'YYYY-MM-DD HH24:MI:SS') >= NOW() - INTERVAL '30 days';

    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = false
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_solar
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND 
          TO_TIMESTAMP(records_tbl.records_time, 'YYYY-MM-DD HH24:MI:SS') >= NOW() - INTERVAL '30 days';

    -- Return the calculated values as a JSON object
    RETURN json_build_object(
        'total_production', total_production,
        'total_grid', total_grid,
        'total_solar', total_solar,
        'total_usage', total_grid + total_solar
    );
END;
$$ LANGUAGE plpgsql;
```
## calculate_weekly_totals
```sql
CREATE OR REPLACE FUNCTION calculate_weekly_totals(id INT)
RETURNS JSON AS $$
DECLARE
    total_production FLOAT;
    total_grid FLOAT;
    total_solar FLOAT;
    total_usage FLOAT;
BEGIN
    -- Calculate total_production in kW hours for the past 7 days based on records_tbl
    SELECT SUM(device_tbl.device_wattage * records_tbl.records_minutes / 60)
    INTO total_production
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND 
          TO_TIMESTAMP(records_tbl.records_time, 'YYYY-MM-DD HH24:MI:SS') >= NOW() - INTERVAL '7 days' AND 
          device_tbl.device_usage = true;

    -- Calculate total_grid and total_solar for the past 7 days based on device_tbl
    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = true
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_grid
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND 
          TO_TIMESTAMP(records_tbl.records_time, 'YYYY-MM-DD HH24:MI:SS') >= NOW() - INTERVAL '7 days';

    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = false
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_solar
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND 
          TO_TIMESTAMP(records_tbl.records_time, 'YYYY-MM-DD HH24:MI:SS') >= NOW() - INTERVAL '7 days';

    -- Return the calculated values as a JSON object
    RETURN json_build_object(
        'total_production', total_production,
        'total_grid', total_grid,
        'total_solar', total_solar,
        'total_usage', total_grid + total_solar
    );
END;
$$ LANGUAGE plpgsql;
```
## calculate_daily_totals
```sql
CREATE OR REPLACE FUNCTION calculate_daily_totals(id INT)
RETURNS JSON AS $$
DECLARE
    total_production FLOAT;
    total_grid FLOAT;
    total_solar FLOAT;
    total_usage FLOAT;
BEGIN
    -- Calculate total_production in kW hours for the current date based on records_tbl
    SELECT SUM(device_tbl.device_wattage * records_tbl.records_minutes / 60)
    INTO total_production
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND DATE(records_tbl.records_time) = CURRENT_DATE AND device_tbl.device_usage = true;

    -- Calculate total_grid and total_solar for the current date based on device_tbl
    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = true
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_grid
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND DATE(records_tbl.records_time) = CURRENT_DATE;

    SELECT SUM(CASE WHEN device_tbl.device_usage = false AND device_tbl.device_normal = false
                    THEN device_tbl.device_wattage * records_tbl.records_minutes / 60 ELSE 0 END)
    INTO total_solar
    FROM records_tbl
    INNER JOIN device_tbl ON records_tbl.device_id = device_tbl.device_id
    WHERE records_tbl.user_id = id AND DATE(records_tbl.records_time) = CURRENT_DATE;

    -- Return the calculated values as a JSON object
    RETURN json_build_object(
        'total_production', total_production,
        'total_grid', total_grid,
        'total_solar', total_solar,
        'total_usage', total_grid + total_solar
    );
END;
$$ LANGUAGE plpgsql;
```
## calculate_hourly_totals
```sql
CREATE OR REPLACE FUNCTION calculate_hourly_totals(id INT)
RETURNS TABLE (
    record_interval TIME,
    total_production_power FLOAT,
    total_usage_power FLOAT
) AS $$
BEGIN
    RETURN QUERY
    SELECT
        time_intervals.record_interval,
        COALESCE(SUM(CASE WHEN device_tbl.device_usage = true THEN (device_tbl.device_wattage * records_tbl.records_minutes / 60.0) ELSE 0 END), 0) AS total_production_power,
        COALESCE(SUM(CASE WHEN device_tbl.device_usage = false THEN (device_tbl.device_wattage * records_tbl.records_minutes / 60.0) ELSE 0 END), 0) AS total_usage_power
    FROM (
        SELECT '00:00:00'::TIME AS record_interval
        UNION ALL SELECT '04:00:00'::TIME
        UNION ALL SELECT '08:00:00'::TIME
        UNION ALL SELECT '12:00:00'::TIME
        UNION ALL SELECT '16:00:00'::TIME
        UNION ALL SELECT '20:00:00'::TIME
    ) AS time_intervals
    LEFT JOIN records_tbl ON
        records_tbl.records_time::TIME >= time_intervals.record_interval
        AND records_tbl.records_time::TIME < time_intervals.record_interval + '4 hours'::INTERVAL
        AND DATE(records_tbl.records_time) = CURRENT_DATE
        AND records_tbl.user_id = id
    LEFT JOIN device_tbl ON
        records_tbl.device_id = device_tbl.device_id
    GROUP BY time_intervals.record_interval
    ORDER BY time_intervals.record_interval;
END;
$$ LANGUAGE plpgsql;
```
## get_hourly_totals
```sql
CREATE OR REPLACE FUNCTION get_time()
RETURNS JSON AS $$

DECLARE
    last_record_time TIMESTAMP;
    next_record_time TIMESTAMP;
BEGIN
    -- Set last_record_time and next_record_time to the current time rounded down to the nearest four-hour interval
    last_record_time := CURRENT_TIMESTAMP;
    last_record_time := CURRENT_DATE + ('00:00:00'::TIME+ (EXTRACT(HOUR FROM last_record_time)::INT / 4 * 4) * INTERVAL '1 HOUR');
    next_record_time := last_record_time + '4 hours'::INTERVAL;

    -- Create the result as a JSON object with the date included
    RETURN json_build_object(
      'recent_time', TO_CHAR(last_record_time, 'YYYY-MM-DD HH24:MI:SS'), -- Format the date
      'next_time', TO_CHAR(next_record_time, 'YYYY-MM-DD HH24:MI:SS')
    );
END;
$$ LANGUAGE plpgsql;
```
## get_time
```sql
CREATE OR REPLACE FUNCTION get_time()
RETURNS JSON AS $$

DECLARE
    last_record_time TIMESTAMP;
    next_record_time TIMESTAMP;
BEGIN
    -- Set last_record_time and next_record_time to the current time rounded down to the nearest four-hour interval
    last_record_time := CURRENT_TIMESTAMP;
    last_record_time := CURRENT_DATE + ('00:00:00'::TIME+ (EXTRACT(HOUR FROM last_record_time)::INT / 4 * 4) * INTERVAL '1 HOUR');
    next_record_time := last_record_time + '4 hours'::INTERVAL;

    -- Create the result as a JSON object with the date included
    RETURN json_build_object(
      'recent_time', TO_CHAR(last_record_time, 'YYYY-MM-DD HH24:MI:SS'), -- Format the date
      'next_time', TO_CHAR(next_record_time, 'YYYY-MM-DD HH24:MI:SS')
    );
END;
$$ LANGUAGE plpgsql;
```