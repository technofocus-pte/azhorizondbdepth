# Lab 3: Implement High Availability and Failover Recovery in Azure HorizonDB

### Estimated Time: 60 minutes

## Scenario

SchedPro Automotive Components GmbH is a Tier 1 supplier of brake, steering, and transmission components to European automotive manufacturers. The company operates six plants with approximately 1,200 connected machines, including CNC machines, presses, welding cells, and industrial robots.

Programmable logic controllers (PLCs) send production data to the Manufacturing Execution System (MES) every few seconds. The data includes temperature, speed, cycle time, downtime, and quality alerts. The MES uses this information to track work orders and calculate **Overall Equipment Effectiveness (OEE)**, a key measure of manufacturing performance.

### The challenge

Last quarter, the MES database at one of SchedPro's German plants experienced an infrastructure failure during the night shift. The operations team had to promote the standby server manually, and database recovery took 38 minutes. Because the PLC gateways can buffer only about two minutes of readings, much of the production data was lost. Supervisors had to reconcile production counts manually, putting a just-in-time customer delivery at risk.

SchedPro also experiences performance issues during shift changes at 06:00, 14:00, and 22:00. More than 40 supervisors access OEE dashboards simultaneously, generating reporting queries on the same database that processes incoming PLC data. This additional workload increases write latency and affects production monitoring.

### The proposed solution

Anja Brandt, VP of Manufacturing IT, has approved an initial deployment of Azure HorizonDB for the MES databases at two German plants. As the platform engineer, you will provision the HorizonDB cluster, configure high availability and read scaling, deploy the database schema, run production monitoring queries, and test failover behavior. The results will help SchedPro evaluate whether HorizonDB meets its availability, data-access, and performance requirements before expanding the deployment to the remaining plants.

### Objectives

By the end of this lab, you will be able to:
- Deploy Azure HorizonDB with PostgreSQL 17 and configure high availability with a readable replica.
- Create a manufacturing database and load sample production data.
- Execute SQL queries to analyze work orders, production events, downtime, and quality alerts.
- Validate read-only and read/write endpoint behavior.
- Initiate a forced failover and monitor database connectivity during recovery.
- Measure the approximate write interruption and validate recovery against the 120-second target.


## Exercise 1: Provision the SchedPro HorizonDB cluster

In this exercise, you provision an Azure HorizonDB cluster for SchedPro's Manufacturing Execution System (MES). Configure PostgreSQL 17, zone-redundant high availability, and one readable replica. You will use the cluster in later exercises to load production data, run monitoring queries, and test failover behavior.

### Task 1: Open the create wizard

1. Open a web browser and navigate to +++ +++https://portal.azure.com/+++.

2. Sign in to the **Azure portal** using the following credentials:

    Username - +++@lab.CloudPortalCredential(User1).Username+++

    TAP Token - +++@lab.CloudPortalCredential(User1).AccessToken+++

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-01.png)

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-02.png)

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-03.png)

3. In the search box at the top of the page, enter `Azure HorizonDB`. Under **Services**, select **Azure HorizonDB**.

    ![](./media/img1.png)

4. Select **Create**.

    ![](./media/img2.png)

### Task 2: Configure the cluster

1. Configure the cluster settings using the values in the following table. Leave any settings not listed at their defaults.

    | **Setting** | **Value** |
    | --- | --- |
    | Subscription | @lab.CloudSubscription.Name |
    | Resource group | @lab.CloudResourceGroup(HorizonDB-RG).Name |
    | Cluster name | `schedpro-mes-@lab.LabInstance.Id` |
    | Region | @lab.CloudResourceGroup(HorizonDB-RG).Location |
    | PostgreSQL version | **17** |
    | vCores | **2** |
    | High availability | **Zone redundant** |
    | Readable HA replicas | **1** |
    | Authentication | **PostgreSQL authentication** |
    | Admin username | +++AdminHorizon+++ |
    | Admin password | +++Password@123!+++ |

    Click **Next.**

    ![](./media/img3.png)
   
    ![](./media/img4.png)

    ![](./media/img5.png)

    ![](./media/img6.png)

### Task 3: Configure networking and create the cluster

1. On the **Networking** tab, make sure the connectivity method is **Public access**.

    ![](./media/img7.png)

2. Under firewall rules, enable **Allow public access from any Azure service within Azure to this cluster**.

    ![](./media/img8.png)

3. Select **Add current client IP address** to add your current public IP address to the firewall rules.

    ![](./media/img9.png)
    
4. Select **Review + create**.

    ![](./media/img10.png)

5. Select **Create**.

    ![](./media/img11.png)
   
6. Wait for 10-15 mins to complete the deployment.

    ![](./media/img12.png)
   
7. Click **Go to resource**.

    ![](./media/img13.png)

### Task 4: Connect to the cluster

1. In the overview, copy the Read-Write endpoint and save it in Notepad. You will use it to connect to the cluster.

    ![](./media/img14.png)
   
3. Open **Cloud Shell** from the Azure portal toolbar. Select **Bash**.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-18.png)

4. Select **No storage account required**, select your subscription, and then select **Apply**. Wait for Azure Cloud Shell to initialize.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-19.png)

5. Run the following command to connect to HorizonDB. Replace `<Read-Write-endpoint>` with your cluster's Read-Write endpoint

    `psql "host=<Read-Write endpoint> port=5432 dbname=postgres user=AdminHorizon sslmode=require"`

    Example:

    `psql "host= schedpro-mes23445.cce37d0f4ffb.centralus.horizondb.azure.com port=5432 dbname=postgres user= AdminHorizon sslmode=require"`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-20.png)

6. Enter the password: Password@123!

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-21.png)

7. Verify that the connection succeeds and the psql prompt appears.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-22.png)


## Exercise 2: Build the MES database

In this exercise, you create the SchedPro MES database, define its schema, load sample production data, and run queries used for factory monitoring. The exercise uses standard PostgreSQL commands to validate database compatibility.

### Task 1: Create the database

Create a dedicated database for SchedPro's MES workload and define connection shortcuts for subsequent tasks.

1. In CloudShell, run the following command to create a database:

    `CREATE DATABASE schedpro;`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-23.png)

2. Reconnect to the newly created database:

    `\c schedpro`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-24.png)


### Task 2: Create the machines table

Create a table to store the factory machines referenced by work orders and production events.

1. In the psql session, run the following command:

    ```
    CREATE TABLE machines (
        machine_id SERIAL PRIMARY KEY,
        plant_code VARCHAR(20) NOT NULL,
        machine_code VARCHAR(30) NOT NULL,
        machine_type VARCHAR(30),
        status VARCHAR(20) DEFAULT 'ACTIVE',
        target_oee NUMERIC(5,2) DEFAULT 85.0
    );
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-25.png)

2. Review the table definition:

    - `SERIAL PRIMARY KEY` generates a unique identifier for each machine.
    - `NOT NULL` requires a value for the plant and machine code.
    - `DEFAULT` supplies a value when status or target OEE is not specified.


3. Verify the table structure:

    `\d machines`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-26.png)


### Task 3: Create the work_orders table

Create a table to track planned and actual production quantities for each work order. A foreign key links each work order to a machine.

1. Run the following command:

    ```
    CREATE TABLE work_orders (
        work_order_id SERIAL PRIMARY KEY,
        machine_id INT REFERENCES machines(machine_id),
        work_order_number VARCHAR(30) NOT NULL,
        part_number VARCHAR(30),
        customer_code VARCHAR(20),
        planned_qty INT,
        actual_qty INT DEFAULT 0,
        status VARCHAR(20),
        shift CHAR(1)
    );
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-27.png)

2. Verify the table structure and inspect its foreign-key constraint:

    `\d work_orders`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-28.png)


### Task 4: Create the production_events table

Create a table for production telemetry collected from PLCs, including sensor readings, downtime events, and quality alerts.

1. Run the following command:

    ```
    CREATE TABLE production_events (
        event_id BIGSERIAL PRIMARY KEY,
        machine_id INT REFERENCES machines(machine_id),
        event_type VARCHAR(30) NOT NULL,
        event_value NUMERIC(12,2),
        plc_id VARCHAR(30),
        recorded_at TIMESTAMPTZ DEFAULT now()
    );
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-29.png)

2. Review the main column definitions:

    - `BIGSERIAL` provides a large auto-incrementing identifier for production events.
    - `NUMERIC(12,2)` stores numeric readings with two decimal places.
    - `TIMESTAMPTZ DEFAULT now()` records the event timestamp when no value is supplied.


3. List the tables in the database:

    `\dt`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-30.png)


### Task 5: Load the sample production data

1. Select **Manage files->Upload** to upload the seed.sql file to Azure Cloud Shell.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-31.png)

2. Navigate to C:\LabFiles\seed.sql and select the file to upload.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-32.png)

3. Enter the following command to exit from psql and return to the Bash prompt:

    `\q`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-33.png)

4. Enter the following command to verify that the file exists in Azure Cloud Shell:

    `ls -lh ~/seed.sql`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-34.png)

5. Run the following command to load the sample data into the schedpro database on Azure HorizonDB:

    `psql "host=<Read-Write endpoint> port=5432 dbname=schedpro user=AdminHorizon sslmode=require" -v ON_ERROR_STOP=1 -f ~/seed.sql`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-35.png)

6. Enter the password: Password@123!

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-36.png)

7. You will get the following output:

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-37.png)

8. Connect to the schedpro database by running the following command:

    `psql "host=<Read-Write endpoint> port=5432 dbname=schedpro user=AdminHorizon sslmode=require"`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-38.png)

9. Enter password: Password@123!

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-39.png)

10. Verify that the sample data has been loaded by running the following queries:

    ```
    SELECT COUNT(*) AS machines
    FROM machines;

    SELECT COUNT(*) AS work_orders
    FROM work_orders;

    SELECT COUNT(*) AS production_events
    FROM production_events;
    ```

    >[!Note] Confirm that each query returns the expected number of records.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-40.png)


### Task 6: Run production queries

Run representative MES queries to review work-order progress and identify recent downtime and quality alerts.

1. Run the following query to view work orders in progress and their completion percentages:

    ```
    SELECT m.plant_code, m.machine_code, wo.work_order_number, wo.part_number,
           wo.actual_qty, wo.planned_qty,
           ROUND(100.0 * wo.actual_qty / NULLIF(wo.planned_qty,0), 1) AS completion_pct
    FROM machines m
    JOIN work_orders wo ON wo.machine_id = m.machine_id
    WHERE wo.status = 'IN_PROGRESS'
    ORDER BY m.plant_code, m.machine_code;
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-41.png)

2. Review the results to compare actual production quantities with planned quantities.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-42.png)

3. Run the following query to identify downtime and quality alerts recorded during the last hour:

    ```
    SELECT m.machine_code, e.event_type, count(*) AS events
    FROM production_events e
    JOIN machines m USING (machine_id)
    WHERE e.recorded_at > now() - interval '1 hour'
      AND e.event_type IN ('DOWNTIME','QUALITY_ALERT')
    GROUP BY m.machine_code, e.event_type
    ORDER BY events DESC;
    ```

4. Review the output.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-43.png)


## Exercise 3: Route reporting queries to the read-only endpoint

During shift changes, production reports can add database workload while PLC gateways continue recording production events. SchedPro needs to separate reporting queries from production writes to maintain responsive manufacturing operations.

Azure HorizonDB supports read scaling through dedicated reader nodes. The read/write endpoint routes connections to the writer node, while the read-only endpoint distributes connections across available reader nodes.

In this exercise, you'll inspect the cluster's node configuration, identify the connection endpoints, run production reports through the read-only endpoint, and verify that write operations are handled through the writer endpoint.

### Task 1: Inspect the writer and reader nodes

Review the cluster's compute configuration and identify the endpoints used for production writes and reporting queries.

1. In the Azure portal, open your HorizonDB cluster created in Exercise 1.

2. Under Settings, select **Compute**.

    ![](./media/img17.png)

3. Select the default pool and review the compute configuration for the default pool and confirm that the cluster has:

    - One Writer node that handles read and write operations.
    
    - At least one Reader node that handles read-only workloads and provides additional high-availability capacity.

    ![](./media/img15.png)

4. Under **Settings**, select **Connect**. Review the **Connection endpoints** table and identify the following endpoints:

    | Endpoint | Role | Purpose |
    |---|---|---|
    | Read/write endpoint | ReadWrite | Routes read and write operations to the writer node. |
    | Read-only endpoint | Read | Routes read-only operations to the available reader nodes. |

    ![](./media/img16.png)
   
5. Copy both endpoint hostnames and save them in Notepad. You will use them in the upcoming task.
   
   ![](./media/img18.png)

### Task 2: Run the production report on the read-only endpoint

Connect to the read-only endpoint and summarize production events across plants and machine types.

1. In Azure Cloud Shell, select **Bash**. If you are connected to psql, enter `\q` to return to the Bash prompt.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-47.png)

2. Run the following command, replacing `<read-only-endpoint>` with the hostname identified in Task 1:

    `psql "host=<read-only-endpoint> port=5432 dbname=schedpro user=AdminHorizon sslmode=require"`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-48.png)

3. Enter password: Password@123!

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-49.png)

4. Confirm that you are on a replica. `pg_is_in_recovery()` is a standard PostgreSQL function that returns `true` on a replica:

    `SELECT pg_is_in_recovery() AS is_replica, current_database();`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-50.png)

5. Run the following query to summarize production events by plant, machine type, and event type:

    ```
    SELECT m.plant_code, m.machine_type, e.event_type,
           count(*) AS events, round(avg(e.event_value),2) AS avg_value
    FROM production_events e
    JOIN machines m USING (machine_id)
    GROUP BY m.plant_code, m.machine_type, e.event_type
    ORDER BY events DESC
    LIMIT 10;
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-51.png)

6. Review the results to identify the most frequently recorded event categories.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-52.png)


### Task 3: Verify that the read-only endpoint rejects writes

Attempt to insert a production event through the read-only endpoint and confirm that the operation is rejected.

1. In the same psql session, run:

    ```
    INSERT INTO production_events (machine_id, event_type, event_value, plc_id)
    VALUES (1, 'PART_PRODUCED', 1, 'PLC-CNC-101');
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-53.png)

2. Confirm that the operation fails with a read-only transaction or permission error. The exact error message may vary.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-54.png)

3. Leave the session with `\q`.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-55.png)


### Task 4: Verify that write operations succeed through the writer endpoint

Connect to the writer node through the read/write endpoint and repeat the INSERT operation.

1. At the Cloud Shell Bash prompt, run the following command, replacing `<read-write-endpoint>` with the read-write hostname identified in Task 1:

    `psql "host=<read-write-endpoint> port=5432 dbname=schedpro user=AdminHorizon sslmode=require"`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-56.png)

2. Enter password: +++Password@123!+++

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-57.png)

3. Run the following statement:

    ```
    SELECT pg_is_in_recovery() AS is_replica;

    INSERT INTO production_events (machine_id, event_type, event_value, plc_id)
    VALUES (1, 'PART_PRODUCED', 1, 'PLC-CNC-101');
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-58.png)

4. Confirm that the insert succeeds.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-59.png)

5. Leave the session with `\q`.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-60.png)


## Exercise 4: Test HorizonDB Failover and Measure Recovery

In this exercise, you will validate SchedPro Automotive Components GmbH's high-availability requirements by initiating a planned failover in Azure HorizonDB while simulating production writes and dashboard reads.

Azure HorizonDB uses a writer node to handle database writes and reader nodes to serve read-only workloads and provide failover capacity. When you initiate a planned failover, HorizonDB promotes the selected reader node to the writer role and updates the read/write endpoint to route connections to the new writer.

SchedPro's PLC gateways can buffer only 120 seconds of production data. You will monitor database connectivity during failover, measure the approximate interruption to successful writes, and compare the observed recovery time with SchedPro's 120-second target.

You will use two monitoring scripts:

- **PLC gateway monitor:** Inserts a heartbeat event through the read/write endpoint approximately every second.

- **OEE dashboard monitor:** Executes a read-only query through the read-only endpoint approximately every second.

You will initiate a planned failover through the Azure portal, observe both monitors, and validate database connectivity and heartbeat records after recovery.

### Task 1: Prepare the monitoring environment

In this task, you will identify the writer and reader nodes and configure the connection settings used by both monitoring scripts.

1. Open the HorizonDB cluster you created in Exercise 1 in the Azure portal.

2. Under **Settings**, select **Connect**. Copy both endpoint hostnames and save them in Notepad. You will use them in the upcoming task.
   
   ![](./media/img21.png)

3. Open Azure Cloud Shell and select **Bash**.

4. Set the connection variables. Replace the endpoint placeholders with the hostnames you copied in step 4.

    ```
    export PGHOST_RW="<read-write-endpoint>"
    export PGHOST_RO="<read-only-endpoint>"
    export PGUSER="AdminHorizon"
    export PGDATABASE="schedpro"
    export PGPORT="5432"
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-64.png)

5. Set the password for the current Cloud Shell session:

    ```
    read -s -p "HorizonDB password: " PGPASSWORD
    echo
    export PGPASSWORD
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-65.png)

    When prompted, enter the PostgreSQL administrator password as +++Password@123!+++

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-66.png)

6. Verify that the primary endpoint accepts a connection:

    `psql "host=$PGHOST_RW port=$PGPORT dbname=$PGDATABASE user=$PGUSER sslmode=require connect_timeout=5" -c "SELECT current_database(), pg_is_in_recovery();"`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-67.png)

    Expected result: current_database() returns schedpro and pg_is_in_recovery() returns false.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-68.png)

7. Verify that the read-only endpoint accepts a connection:

    `psql "host=$PGHOST_RO port=$PGPORT dbname=$PGDATABASE user=$PGUSER sslmode=require connect_timeout=5" -c "SELECT current_database(), pg_is_in_recovery();"`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-69.png)

    Expected result: current_database() returns schedpro and pg_is_in_recovery() normally returns true when the reader endpoint connects to a standby replica.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-70.png)

    If either connection fails, verify the endpoint hostname, firewall settings, database name, username, and password before continuing.


### Task 2: Create the monitoring scripts

In this task, you will create a script that repeatedly checks database availability and records the time of successful and failed operations.

1. In Cloud Shell, create a file named `watch.sh`:

    ```
    cat > watch.sh <<'EOF'
    #!/usr/bin/env bash
    set -u

    MODE="${1:-ro}"

    case "$MODE" in
      rw) HOST="$PGHOST_RW" ;;
      ro) HOST="$PGHOST_RO" ;;
      *)
        echo "Usage: ./watch.sh rw|ro"
        exit 1
        ;;
    esac

    CONN="host=$HOST port=$PGPORT dbname=$PGDATABASE user=$PGUSER sslmode=require connect_timeout=2"
    down_since=""

    while true; do
      if [ "$MODE" = "rw" ]; then
        SQL="INSERT INTO production_events
          (machine_id, event_type, event_value, plc_id)
          VALUES (1, 'HEARTBEAT', 1, 'PLC-WATCH')
          RETURNING event_id;"
      else
        SQL="SELECT 'read OK, replica=' || pg_is_in_recovery()::text;"
      fi

      OUT=$(psql "$CONN" -X -w -v ON_ERROR_STOP=1 -tA -c "$SQL" 2>&1)
      RC=$?
      NOW=$(date '+%H:%M:%S')

      if [ "$RC" -eq 0 ]; then
        if [ -n "$down_since" ]; then
          echo "$NOW RECOVERED after approximately $(( $(date +%s) - down_since )) seconds"
          down_since=""
        fi
        echo "$NOW UP - $(echo "$OUT" | head -1)"
      else
        if [ -z "$down_since" ]; then
          down_since=$(date +%s)
          echo "$NOW DOWN - outage detected"
        fi
        echo "$NOW DOWN - $(echo "$OUT" | head -1)"
      fi

      sleep 1
    done
    EOF
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-71.png)

2. Review the script:

    - The rw mode inserts a heartbeat record through the read/write endpoint.
    - The ro mode runs a read-only query through the reader endpoint.
    - Each iteration records a timestamp and the result.
    - When an operation fails and later succeeds, the script reports the approximate observed interruption.
    - The `-w` option prevents psql from repeatedly prompting for a password.


3. Make the script executable using the following command:

    `chmod +x watch.sh`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-72.png)

4. Verify that the file exists:

    `ls -l watch.sh`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-73.png)

5. Run the following command:

    `sed -i 's/connect_timeout=2/connect_timeout=10/' watch.sh`


### Task 3: Start the PLC gateway and dashboard monitors

In this task, you will establish a baseline before initiating the failover.

1. Open a second Azure Cloud Shell Bash session in another browser tab.

2. In the second session, repeat the environment-variable setup from Task 1, using the same endpoint hostnames, username, database name, and password.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-74.png)

3. Create `watch.sh` in the second session by repeating Task 2 and make it executable.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-75.png)

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-76.png)

4. In the first Cloud Shell session, start the PLC gateway monitor:

    `./watch.sh rw`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-77.png)

5. In the second Cloud Shell session, start the OEE dashboard monitor:

    `./watch.sh ro`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-78.png)

6. Observe both outputs for at least 10 seconds.

    Expected result:
    - The PLC gateway monitor displays successful `INSERT` operations.
    - The dashboard monitor displays successful reads and the replica status.
    - Both monitors continue to print timestamped results approximately once per second.

    Output from the PLC gateway monitor:

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-79.png)

    Output from the OEE dashboard monitor:

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-80.png)


7. Leave both monitors running.

    If either monitor reports a connection failure before the failover begins, stop and troubleshoot it before proceeding.


### Task 4: Initiate a forced failover in Azure HorizonDB

In this task, you will simulate an unplanned database interruption while the PLC gateway and OEE dashboard monitoring scripts continue running. You will observe how Azure HorizonDB handles the failover and restores database connectivity.

1. Return to the Azure portal and open the HorizonDB cluster you created in Exercise 1.

2. Under **Settings**, select **High availability**.

    ![](./media/img19.png)

3. Select **Failover**. Again select **Failover** to confirm.

    ![](./media/img20.png)

5. Select **Fail over.**

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-84.png)

6. While the failover is in progress, observe both Cloud Shell sessions. Do not stop the monitoring scripts.

7. Record the results in the following table.

    | **Observation** | **PLC gateway monitor (rw)** | **OEE dashboard monitor (ro)** |
    | --- | --- | --- |
    | Before failover | Successful heartbeat inserts | Successful reads |
    | During failover | Record any connection failures | Record successful reads or interruptions |
    | After failover | Record when successful inserts resume | Record when reads resume, if interrupted |
    | Replica status | Not applicable to the insert output | Record the reported pg_is_in_recovery() value |

    **Window 1 output - PLC gateway monitor (rw):**

    The write monitor may report connection failures during failover and should resume successful inserts when the read/write endpoint becomes available again.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-85.png)

    **Window 2 output - OEE dashboard monitor (ro):**

    The reader endpoint's reported replica status may change after failover. A true result indicates that the current connection is to a standby; a false result indicates that it is connected to a primary.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-86.png)

    >[!Note] The exact interruption duration and number of failed checks depend on the environment. Do not assume that either endpoint will remain continuously available.


### Task 5: Validate committed production data

In this task, you will verify that the database remains accessible after failover and that heartbeat records successfully written by the PLC gateway are present.

1. In both Cloud Shell sessions, press Ctrl+C to stop the monitoring scripts.

2. In either Cloud Shell session, connect through the read/write endpoint:

    `psql "host=$PGHOST_RW port=$PGPORT dbname=$PGDATABASE user=$PGUSER sslmode=require connect_timeout=10"`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-87.png)

3. Run the following query to count the committed heartbeat records:

    ```
    SELECT
    count(*) AS committed_heartbeats
    FROM production_events
    WHERE event_type = 'HEARTBEAT'
    AND plc_id = 'PLC-WATCH';
    ```

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-88.png)

4. Confirm that the query completes successfully and returns a count.

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-89.png)

    >[!Note] The heartbeat count can include records from previous monitoring runs that used the same PLC-WATCH identifier. Therefore, use the count to confirm that heartbeat records exist, not as an exact measure of the writes completed during this failover test.

5. Exit the PostgreSQL session:

    `\q`

    ![Screenshot](https://raw.githubusercontent.com/technofocus-pte/azhorizondbdepth/refs/heads/main/Labguides/Lab%203/media/image-92.png)

## Summary

In this lab, you deployed Azure HorizonDB with PostgreSQL 17, configured zone-redundant high availability with a readable replica, and created the schedpro database to support manufacturing operations. You loaded sample data, executed SQL queries to analyze production activities, and validated read-only and read/write endpoint behavior. Finally, you initiated a failover, monitored database connectivity, measured the approximate write interruption, and validated recovery against SchedPro's 120-second recovery target.
