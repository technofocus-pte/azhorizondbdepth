# Lab 2: Optimize and Scale Northstar's Workload with Azure HorizonDB

**Estimated duration:** 55 minutes

## Scenario

Northstar Manufacturing Inc. now stores its equipment and maintenance data in Azure HorizonDB (Lab 1). The next milestone is to stream sensor telemetry from its CNC machines, hydraulic presses, and industrial robots into the same database. As ingestion ramps up, two problems surface almost immediately:

- Plant managers report that the shift-end dashboard is slow.
- The maintenance planners' fleet-wide report competes with ingestion writes for resources on the same node.

You're the database engineer responsible for fixing both problems. You load a realistic telemetry workload, use pg_stat_statements to find the most expensive queries, and fix the worst one with an index. You then scale out reads by adding a reader node and routing the reporting workload to the read-only endpoint. Finally, you scale up the compute size and observe how the change affects the cluster.

> **Pre-requisites:**
>
> To execute this lab first complete Lab 1.

## Objectives

After you complete this lab, you'll be able to:

- Describe compute pools, writer nodes, reader nodes, and the read-write and read-only endpoints.
- Allow and install pg_stat_statements by using a custom parameter group.
- Identify the most expensive queries and read an execution plan with EXPLAIN (ANALYZE, BUFFERS).
- Improve a slow query by creating an index.
- Scale out reads by adding a reader node and connecting to the read-only endpoint.
- Scale up a compute pool and describe its effect on connections.
- Choose between scaling up and scaling out for a given symptom.

## Exercise 1: Build the workload and baseline it

In this exercise, you enable query statistics, load two million telemetry readings, and record how a typical dashboard query performs before any tuning. This baseline gives you a reference point for every improvement that follows.

### Task 1: Allow the pg_stat_statements extension

The pg_stat_statements library is preloaded on every HorizonDB instance. For security, you must still add the extension to the allow list and then install it. The allow list is the azure.extensions parameter, which lives in the parameter group that's assigned to the compute pool. In this task, you create a custom parameter group, assign it to the pool, and update the allow list.

1. In the Azure portal, open your HorizonDB cluster. Under **Settings**, select **Compute**, and then select **defaultpool**. Notice that the pool uses a default parameter group. Default groups are read-only, so you need a custom group to change parameters.

   ![Screenshot](media/image1.png)

   ![Screenshot](media/image2.png)

   ![Screenshot](media/image3.png)

2. Select **Parameters** from left navigation. Select **+Create parameter group**.

   ![Screenshot](media/image4.png)

3. Create a custom parameter group with the following values. Leave all other settings at their defaults.

   | Setting            | Value                               |
   |--------------------|-------------------------------------|
   | Subscription       | Your lab subscription               |
   | Resource group     | HorizonDB-RG                        |
   | Name               | northstar-perf- @lab.LabInstance.Id |
   | Region             | Canada Central                      |
   | PostgreSQL version | 17                                  |

   Select **Next.**

   ![Screenshot](media/image5.png)

   ![Screenshot](media/image6.png)

4. Search for +++shared_preload_libraries+++ and then select **pg_stat_statements**.

   ![Screenshot](media/image7.png)

5. Search for +++pg_stat_statements.track+++ and set the value to **top** for pg_stat_statements parameter.

    ![Screenshot](media/img7.png)

6. Search for +++azure.extension+++ and then select **pg_stat_statements**. Select **Create**.

   ![Screenshot](media/image8.png)

7. Wait for few minutes to complete the deployment. Then select **Go to resource**.

   ![Screenshot](media/image9.png)

8. Open the newly created parameter group.

   ![Screenshot](media/image10.png)

9. Under **Compute pools**, select **Add compute pool**, select the checkbox for your cluster's **defaultpool**, and then select **Add**.

   ![Screenshot](media/image11.png)

   ![Screenshot](media/image12.png)

10. Verify that the assignment to **defaultpool** shows as complete. Because azure.extensions is a dynamic parameter, no restart is required.

   ![Screenshot](media/image13.png)

11. To verify, open your cluster, then from the left navigation, select Setting->Parameters. There you can see the newly created parameter is selected.

    ![Screenshot](media/image14.png)

### Task 2: Connect and install the extension

Now that the extension is on the allow list, you connect to the database and install it. After installation, PostgreSQL begins collecting statistics for every statement that runs.

1. Navigate to HorizonDB and copy **Read-Write** **endpoint** in the notepad we will use in the next upcoming task.

   ![Screenshot](media/image15.png)

2. Open Azure Cloud Shell (Bash) and connect to the Northstar database. Replace \<read-write-endpoint\> with the **Read-Write** **endpoint** that you saved in the above step.

   ```bash
   psql "host=<read-write-endpoint> port=5432 dbname=northstar_ops user=NorthstarAdmin sslmode=require"
   ```

   Enter the password +++ Password@123!+++ when prompted.

   ![Screenshot](media/image16.png)

3. Confirm that the allow list is in effect:

   ```sql
   SHOW azure.extensions;
   ```

   **Expected result:** The value includes pg_stat_statements.

   ![Screenshot](media/image17.png)

4. Install the extension and check its version:

   ```sql
   CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

   SELECT extname, extversion
   FROM pg_extension
   WHERE extname = 'pg_stat_statements';
   ```

   **Expected result:** One row for pg_stat_statements. Version 1.11 is the version listed for PostgreSQL 17.

   ![Screenshot](media/image18.png)

   ![Screenshot](media/image19.png)

### Task 3: Create and load the telemetry table

In this task, you create the sensor_readings table and populate it with two million rows that simulate telemetry from the three machines you created in Lab 1.

1. Create the table. A foreign key links each reading to the equipment table from Lab 1.

   ```sql
   CREATE TABLE sensor_readings (
     reading_id     BIGSERIAL PRIMARY KEY,
     equipment_id   INT NOT NULL REFERENCES equipment(equipment_id),
     reading_time   TIMESTAMPTZ NOT NULL,
     temperature_c  NUMERIC(5,2) NOT NULL,
     vibration_mm_s NUMERIC(6,3) NOT NULL,
     pressure_kpa   NUMERIC(7,2) NOT NULL
   );
   ```

   ![Screenshot](media/image20.png)

2. Load two million readings. One reading arrives every two seconds, spread across the three machines from Lab 1. The load can take up to a minute.

   ```sql
   INSERT INTO sensor_readings
     (equipment_id, reading_time, temperature_c, vibration_mm_s, pressure_kpa)
   SELECT
     1 + (g % 3),
     TIMESTAMPTZ '2026-10-01 00:00:00+00' + (g * interval '2 seconds'),
     ROUND((60 + random() * 40)::numeric, 2),
     ROUND((random() * 8)::numeric, 3),
     ROUND((200 + random() * 100)::numeric, 2)
   FROM generate_series(1, 2000000) AS g;
   ```

   ![Screenshot](media/image21.png)

3. Refresh the planner statistics and verify the result:

   ```sql
   ANALYZE sensor_readings;

   SELECT COUNT(*) AS total_readings,
          pg_size_pretty(pg_total_relation_size('sensor_readings')) AS table_size
   FROM sensor_readings;
   ```

   **Expected result:** total_readings is 2000000.

   ![Screenshot](media/image22.png)

### Task 4: Measure the baseline

The shift-end dashboard shows one machine for one day. In this task, you turn on timing and capture the execution plan for that query before any tuning.

1. Turn on timing and clear earlier statistics:

   ```
   \timing on
   ```
   ```sql
   SELECT pg_stat_statements_reset();
   ```

   ![Screenshot](media/img8.png)

2. Run the dashboard query with its execution plan:

   ```sql
   EXPLAIN (ANALYZE, BUFFERS)
   SELECT date_trunc('hour', reading_time) AS hour,
          ROUND(AVG(temperature_c), 2) AS avg_temp,
          MAX(vibration_mm_s) AS max_vibration
   FROM sensor_readings
   WHERE equipment_id = 2
     AND reading_time >= TIMESTAMPTZ '2026-11-10 00:00:00+00'
     AND reading_time <  TIMESTAMPTZ '2026-11-11 00:00:00+00'
   GROUP BY 1
   ORDER BY 1;
   ```

   **Expected result:** The plan scans the whole table (a Seq Scan or Parallel Seq Scan on sensor_readings) to return about 14,400 rows. Record the **Execution Time** at the bottom of the output. You compare against it later.

   ![Screenshot](media/image24.png)

   ![Screenshot](media/image25.png)

   ![Screenshot](media/image26.png)

## Exercise 2: Find and fix the slow query

In production, you rarely know in advance which query is the problem. In this exercise, you generate a realistic workload, let the database report which queries cost the most, and then fix the worst offender with an index.

### Task 1: Generate a realistic workload

Run both the dashboard query and the fleet report so that pg_stat_statements has representative data to analyze.

1. Run the dashboard query three times without EXPLAIN. Use the up arrow to repeat it.

   ```sql
   SELECT date_trunc('hour', reading_time) AS hour,
          ROUND(AVG(temperature_c), 2) AS avg_temp,
          MAX(vibration_mm_s) AS max_vibration
   FROM sensor_readings
   WHERE equipment_id = 2
     AND reading_time >= TIMESTAMPTZ '2026-11-10 00:00:00+00'
     AND reading_time <  TIMESTAMPTZ '2026-11-11 00:00:00+00'
   GROUP BY 1
   ORDER BY 1;
   ```

   ![Screenshot](media/image27.png)

   ![Screenshot](media/image28.png)

2. Run the fleet report once. It reads every reading and joins to equipment.

   ```sql
   SELECT e.plant_name,
          e.equipment_name,
          COUNT(*) AS readings,
          ROUND(AVG(s.temperature_c), 2) AS avg_temp,
          MAX(s.vibration_mm_s) AS peak_vibration
   FROM sensor_readings AS s
   JOIN equipment AS e ON e.equipment_id = s.equipment_id
   GROUP BY e.plant_name, e.equipment_name
   ORDER BY peak_vibration DESC;
   ```

   ![Screenshot](media/image29.png)

### Task 2: Identify the most expensive statements

Query the pg_stat_statements view to see which statements consume the most execution time.

1. Query the statistics:

   ```sql
   SELECT calls,
          ROUND(total_exec_time::numeric, 1) AS total_ms,
          ROUND(mean_exec_time::numeric, 1) AS mean_ms,
          rows,
          LEFT(query, 70) AS query
   FROM pg_stat_statements
   ORDER BY total_exec_time DESC
   LIMIT 5;
   ```

   **Expected result:** The dashboard query appears with calls of 3 or more and a high total time, because it repeats. The fleet report has a single call but a high mean time.

   ![Screenshot](media/img9.png)

> **Why this matters** Sorting by total time finds queries that are costly because they run often. Sorting by mean time finds queries that are individually heavy. They need different fixes: an index for the first, and read offloading or more compute for the second.

### Task 3: Fix the dashboard query with an index

The dashboard filters on equipment_id and a time range, so a composite index on those two columns matches the access pattern. In this task, you create the index, then compare the dashboard query and the fleet report before and after.

1. Create the index and refresh statistics:

   ```sql
   CREATE INDEX idx_sensor_readings_equipment_time
     ON sensor_readings (equipment_id, reading_time);

   ANALYZE sensor_readings;
   ```

   ![Screenshot](media/image31.png)

2. Run the dashboard query with its plan again (the same query as in Exercise 1, Task 4, Step 2):

   ```sql
   EXPLAIN (ANALYZE, BUFFERS)
   SELECT date_trunc('hour', reading_time) AS hour,
          ROUND(AVG(temperature_c), 2) AS avg_temp,
          MAX(vibration_mm_s) AS max_vibration
   FROM sensor_readings
   WHERE equipment_id = 2
     AND reading_time >= TIMESTAMPTZ '2026-11-10 00:00:00+00'
     AND reading_time <  TIMESTAMPTZ '2026-11-11 00:00:00+00'
   GROUP BY 1
   ORDER BY 1;
   ```

   **Expected result:** The plan now uses idx_sensor_readings_equipment_time (an Index Scan or Bitmap Heap Scan) and reads far fewer buffers. The **Execution Time** is much lower than your baseline.

   ![Screenshot](media/image32.png)

   ![Screenshot](media/image33.png)

3. Run the fleet report plan again and compare:

   ```sql
   EXPLAIN (ANALYZE, BUFFERS) SELECT e.plant_name, COUNT(*) FROM sensor_readings s JOIN equipment e ON e.equipment_id = s.equipment_id GROUP BY e.plant_name;
   ```

   **Expected result:** This query still scans the whole table, because it needs every row. An index can't fix it. This is the query to move off the writer in the next exercise.

   ![Screenshot](media/image34.png)

   ![Screenshot](media/image35.png)

4. Enter +++\q+++ to exit psql.

   ![Screenshot](media/image36.png)

## Exercise 3: Scale out reads

The fleet report needs all the data, so tuning can't remove its cost. Instead, you move it to a reader node so that it stops competing with ingestion on the writer. Reader nodes read from the same shared storage, so a new reader node requires no data copy.

### Task 1: Add a reader node

In this task, you add a reader node to the compute pool and get the read-only endpoint that routes read traffic to it.

1. In the Azure portal, open your HorizonDB, then select Setting->Compute->**defaultpool**, and select **Configure**.

   ![Screenshot](media/image37.png)

   ![Screenshot](media/image38.png)

2. Under **Pool**, set **Nodes** to **2** (1 read/write node and 1 reader node). The total includes the writer.

   ![Screenshot](media/image39.png)

3. Under **High availability**, select **Zone redundant**. If your region doesn't support it, select **Any zone**. Save the change and wait for the update to finish. Adding a reader node doesn't cause downtime for the cluster.

   ![Screenshot](media/image40.png)

4. On the pool page, confirm that the pool now lists one writer node and one reader node, each with its availability zone.

   ![Screenshot](media/image41.png)

   ![Screenshot](media/image42.png)

5. Copy the pool's read-only endpoint host name into Notepad. You need it in the next task.

   ![Screenshot](media/image43.png)

### Task 2: Run the reporting workload on the read-only endpoint

In this task, you connect to the read-only endpoint, confirm that you're on a reader node, run the fleet report there, and verify that the endpoint rejects writes.

1. In Cloud Shell, connect to the read-only endpoint:

   ```bash
   psql "host=<read-only-endpoint> port=5432 dbname=northstar_ops user=NorthstarAdmin sslmode=require"
   ```

   Enter the password +++ Password@123!+++ when prompted.

   ![Screenshot](media/image44.png)

2. Confirm that you're on a reader node:

   ```sql
   SELECT pg_is_in_recovery();
   ```

   **Expected result:** t (true). A writer node returns f.

   ![Screenshot](media/image45.png)

3. Run the fleet report from Exercise 2, Task 1, Step 2.

   **Expected result:** The report returns the same three rows as it did on the writer.

   ![Screenshot](media/image46.png)

4. Try to write through the read-only endpoint:

   ```sql
   INSERT INTO sensor_readings
     (equipment_id, reading_time, temperature_c, vibration_mm_s, pressure_kpa)
   VALUES (1, now(), 70.00, 1.000, 250.00);
   ```

   **Expected result:** The statement fails with an error that the transaction is read-only. Writes must go through the read-write endpoint.

   > **Important** The read-only endpoint enforces read-only access only when the pool has reader nodes. With no reader nodes, it routes to the writer and doesn't reject writes. Always confirm that a reader node exists before you rely on the read-only endpoint.

   ![Screenshot](media/image47.png)

5. Enter `\q` to exit psql.

> **Why this matters** The application needs no routing logic. Dashboards and reports use the read-only endpoint, ingestion uses the read-write endpoint, and the read-only endpoint spreads connections across all reader nodes as you add more. A single report doesn't get faster by itself. The gain is that reads no longer take CPU from the writer.

## Exercise 4: Scale up the compute pool

Some problems need more CPU or memory per node, such as large joins or high connection counts. You scale up by changing the vCores of the pool. In this exercise, you increase the vCores and observe the effect on the workload.

> **Important** Scaling up restarts the compute. The database is briefly unavailable and existing connections drop. The change applies immediately, with no confirmation prompt, and you can't cancel it. Always route read traffic to the read-only endpoint before you increase vCores, and schedule scale-up outside peak hours.

### Task 1: Change the vCores

1. In the portal, open your cluster, select Setting->Compute->**defaultpool**, and then select **Configure**. Note the current vCores (2).

   ![Screenshot](media/image48.png)

   ![Screenshot](media/image49.png)

2. Increase vCores to **4**. And Save the changes.

   > **Note** All nodes in a pool share the same compute configuration, so the writer and the reader node scale together.

   ![Screenshot](media/image50.png)

3. Wait until it reports that the update succeeded. It will sometimes take few minutes.

   ![Screenshot](media/image51.png)

### Task 2: Observe the effect

After the restart, reconnect and rerun the fleet report to see what changed and what didn't.

1. Reconnect to the read-write endpoint:

   ```bash
   psql "host=<read-write-endpoint> port=5432 dbname=northstar_ops user=NorthstarAdmin sslmode=require"
   ```

   Enter the password +++ Password@123!+++ when prompted.

   ![Screenshot](media/image52.png)

2. Run the fleet report again with timing on:

   ```sql
   \timing on

   SELECT e.plant_name,
          e.equipment_name,
          COUNT(*) AS readings,
          ROUND(AVG(s.temperature_c), 2) AS avg_temp,
          MAX(s.vibration_mm_s) AS peak_vibration
   FROM sensor_readings AS s
   JOIN equipment AS e ON e.equipment_id = s.equipment_id
   GROUP BY e.plant_name, e.equipment_name
   ORDER BY peak_vibration DESC;
   ```

   **Expected result:** The data and the index are unchanged, because storage isn't affected by compute scaling. The first run after a restart can be slower while caches warm up. Run the query a second time before you compare it with the earlier timing.

   ![Screenshot](media/image53.png)

3. Enter `\q` to exit psql.

## Exercise 5: Clean up resources

To avoid unnecessary charges, delete the resources that you created for this lab. Complete this exercise only if you're authorized to delete the cluster and the environment is dedicated to this lab.

### Task 1: Remove the resource lock

A Delete lock blocks deletion until an authorized user removes it. Remove the lock before you try to delete the cluster.

1. In the Azure portal, open your HorizonDB cluster.
2. Select **Settings** > **Locks**.

   ![Screenshot](media/image54.png)

3. Select **northstar-hdb-delete-lock**, and then select **Delete** to remove the lock.

   ![Screenshot](media/image55.png)

4. Select **Delete** to confirm.

   ![Screenshot](media/image56.png)

5. Confirm that the lock no longer appears in the list.

   ![Screenshot](media/image57.png)

### Task 2: Delete the cluster

1. Open the cluster's **Overview** page. Select **Delete**. Review the resource details, and then select **Delete** to permanently delete the cluster.

   ![Screenshot](media/image58.png)

2. Now delete the parameter group. So select three dots ->Delete.

   ![Screenshot](media/image59.png)

3. Confirm +++delete+++ and select Delete.

   ![Screenshot](media/image60.png)

## Lab summary

In this lab, you created a custom parameter group, allowed and installed pg_stat_statements, and loaded two million telemetry readings into the Northstar database. You used query statistics and execution plans to find the slow dashboard query and fixed it with a composite index. You then added a reader node so that the fleet report could run on the read-only endpoint instead of the writer. Finally, you scaled up the compute pool and observed that the change restarts the compute.
