# MySQL Master-Slave Real-Time Database Replication (Ubuntu / Multi-OS)

A comprehensive guide and reference implementation for configuring **MySQL Master-Slave (Source-Replica) Asynchronous Real-Time Replication**. 

This setup provides high availability, fault tolerance, data redundancy, real-time offsite backup capability, and read scaling by duplicating all write operations executed on the **Master node** to one or more **Slave nodes** in near real time.

---

## 📋 Table of Contents

- [Overview & Architecture](#-overview--architecture)
- [Key Features](#-key-features)
- [System Requirements & Network Setup](#-system-requirements--network-setup)
- [How Replication Works](#-how-replication-works)
- [Step-by-Step Implementation Guide](#-step-by-step-implementation-guide)
  - [Phase 1: Master Node Configuration](#phase-1-master-node-configuration)
  - [Phase 2: Replication User Creation on Master](#phase-2-replication-user-creation-on-master)
  - [Phase 3: Database Dump & Initial Synchronization](#phase-3-database-dump--initial-synchronization)
  - [Phase 4: Slave Node Configuration](#phase-4-slave-node-configuration)
  - [Phase 5: Initiating & Testing Replication](#phase-5-initiating--testing-replication)
- [Scripts & Command Quick Reference](#-scripts--command-quick-reference)
- [Troubleshooting & Monitoring](#-troubleshooting--monitoring)
- [Security Considerations](#-security-considerations)
- [License & References](#-license--references)

---

## 🏗 System Architecture

```
                    +-----------------------------+
                    |        Client App /         |
                    |     Write Operations        |
                    +--------------+--------------+
                                   |
                                   v
                    +-----------------------------+
                    |    MySQL MASTER Node        |
                    |    IP: 192.168.1.100        |
                    |    Server-ID: 1             |
                    |    Binary Logs: ENABLED     |
                    +--------------+--------------+
                                   |
                         Binary Log Stream
                      (Asynchronous/Real-time)
                                   |
                                   v
                    +-----------------------------+
                    |    MySQL SLAVE Node         |
                    |    IP: 192.168.1.101        |
                    |    Server-ID: 2             |
                    |    Relay Logs: ENABLED      |
                    +--------------+--------------+
                                   |
                    +--------------+--------------+
                    |       Backup / Read         |
                    |      Analytics Queries      |
                    +-----------------------------+
```

### Architectural Breakdown
- **Master Node (Source):** Handles primary write queries (`INSERT`, `UPDATE`, `DELETE`, `CREATE`, etc.). Logs all transactional state modifications into binary log files (`mysql-bin`).
- **Slave Node (Replica / Backup):** Connects to the Master node via dedicated replication credentials. Reads binary logs, writes them to local relay logs, and executes those events sequentially to maintain an identical database state.

---

## 🚀 Key Features

- **Real-Time Data Duplication:** Low latency replication ensures minimal data lag between master and backup instances.
- **Data Loss Mitigation:** Immediate off-server mirroring protects against localized hardware failures, OS corruptions, or accidental data loss.
- **Read Workload Offloading:** Heavy reporting, analytical queries, and backup dumps (e.g., `mysqldump`) can run on the Slave without locking production tables on the Master.
- **High Availability Base:** Provides the foundational layer for automated failover setups (using tools like Orchestrator, ProxySQL, or Keepalived).

---

## 💻 System Requirements & Network Setup

### Hardware / Environment Specifications
- **Operating Systems:** Ubuntu Linux 18.04 / 20.04 / 22.04 LTS (or cross-platform environments such as Windows / Linux hybrid node setups).
- **Database Server:** MySQL Server 5.7+ or 8.0+.
- **Network:** Direct IP connectivity over standard MySQL port `3306` (or custom configured port).

### Example IP Configuration
| Node Role | Hostname / OS | IP Address | Server ID | Config File Path |
| :--- | :--- | :--- | :--- | :--- |
| **Master Node** | `db-master` (Ubuntu/Win) | `192.168.1.100` | `1` | `/etc/mysql/mysql.conf.d/mysqld.cnf` or `my.ini` |
| **Slave Node** | `db-slave` (Ubuntu/Win) | `192.168.1.101` | `2` | `/etc/mysql/mysql.conf.d/mysqld.cnf` or `my.ini` |

---

## ⚙️ How Replication Works

1. **Write Event:** A write transaction completes on the Master.
2. **Binary Logging:** The Master writes the modifications to its **Binary Log (`mysql-bin.XXXXXX`)**.
3. **IO Thread Fetch:** The Slave's **I/O Thread** connects to the Master, reads the new binary log events, and copies them into the Slave's local **Relay Log (`mysql-relay-bin.XXXXXX`)**.
4. **SQL Thread Execution:** The Slave's **SQL Thread** reads the Relay Log and applies the queries locally, mirroring the Master's state.

---

## 📝 Step-by-Step Implementation Guide

### Phase 1: Master Node Configuration

1. **Edit MySQL Configuration File:**
   Open `/etc/mysql/mysql.conf.d/mysqld.cnf` (Linux) or `my.ini` (Windows) on the Master node:
   ```bash
   sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
   ```

2. **Configure Master Settings:**
   Ensure `bind-address` allows remote connections, assign a unique `server-id`, and enable binary logging:
   ```ini
   [mysqld]
   # Allow connections from any IP (or restrict to your internal subnet)
   bind-address            = 0.0.0.0

   # Master Server Identification
   server-id               = 1

   # Binary Logging Setup
   log_bin                 = /var/log/mysql/mysql-bin.log
   binlog_do_db            = target_database_name   # (Optional) Restrict replication to a specific DB
   ```

3. **Restart MySQL Service:**
   ```bash
   sudo systemctl restart mysql
   ```

---

### Phase 2: Replication User Creation on Master

Log into MySQL on the Master node as `root`:
```sql
sudo mysql -u root -p
```

Create a dedicated replication user granted privileges from the Slave IP address (or `%` for dynamic subnets):
```sql
-- Create the replication user
CREATE USER 'repl_user'@'192.168.1.101' IDENTIFIED BY 'StrongPassword123!';

-- Grant replication slave privileges
GRANT REPLICATION SLAVE ON *.* TO 'repl_user'@'192.168.1.101';

-- Apply privilege changes
FLUSH PRIVILEGES;
```

---

### Phase 3: Database Dump & Initial Synchronization

To ensure both Master and Slave start at the exact same state:

1. **Lock Tables & Fetch Master Coordinates:**
   ```sql
   FLUSH TABLES WITH READ LOCK;
   SHOW MASTER STATUS;
   ```
   *Note down the current values for **File** (e.g., `mysql-bin.000001`) and **Position** (e.g., `154`).*

2. **Export Database Backup (in another terminal):**
   ```bash
   mysqldump -u root -p --databases target_database_name > db_initial_backup.sql
   ```

3. **Unlock Master Tables:**
   ```sql
   UNLOCK TABLES;
   ```

4. **Transfer Backup File to Slave Node:**
   ```bash
   scp db_initial_backup.sql user@192.168.1.101:/tmp/
   ```

---

### Phase 4: Slave Node Configuration

1. **Edit MySQL Configuration File on Slave:**
   ```bash
   sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
   ```

2. **Configure Slave Settings:**
   ```ini
   [mysqld]
   # Unique Server ID (Must differ from Master)
   server-id               = 2

   # Relay Log Settings
   relay-log               = /var/log/mysql/mysql-relay-bin
   log_bin                 = /var/log/mysql/mysql-bin.log
   binlog_do_db            = target_database_name
   ```

3. **Restart MySQL Service:**
   ```bash
   sudo systemctl restart mysql
   ```

4. **Import Initial Database Dump on Slave:**
   ```bash
   mysql -u root -p < /tmp/db_initial_backup.sql
   ```

---

### Phase 5: Initiating & Testing Replication

1. **Configure Master Coordinates on Slave Node:**
   Log into MySQL on the Slave:
   ```sql
   sudo mysql -u root -p
   ```
   Execute the `CHANGE MASTER TO` command with the coordinates saved in Phase 3:
   ```sql
   CHANGE MASTER TO
     MASTER_HOST='192.168.1.100',
     MASTER_USER='repl_user',
     MASTER_PASSWORD='StrongPassword123!',
     MASTER_LOG_FILE='mysql-bin.000001',
     MASTER_LOG_POS=154;
   ```

2. **Start Slave Replication:**
   ```sql
   START SLAVE;
   ```

3. **Verify Replication Status:**
   ```sql
   SHOW SLAVE STATUS\G
   ```
   **Verification Checkpoints:**
   - `Slave_IO_Running: Yes`
   - `Slave_SQL_Running: Yes`
   - `Seconds_Behind_Master: 0` (or low integer value)

4. **Validation Test:**
   - Create a table or insert rows on the **Master** node.
   - Query the **Slave** node database to confirm records appear instantaneously.

---

## 📜 Scripts & Command Quick Reference

### Master Operations (`master_setup.sql`)
```sql
-- 1. Create Replication User
CREATE USER 'repl_user'@'%' IDENTIFIED BY 'SecurePassWord123!';
GRANT REPLICATION SLAVE ON *.* TO 'repl_user'@'%';
FLUSH PRIVILEGES;

-- 2. Check Binary Log Status
SHOW MASTER STATUS;
```

### Slave Operations (`slave_setup.sql`)
```sql
-- 1. Configure Replication Connection
CHANGE MASTER TO
  MASTER_HOST='192.168.1.100',
  MASTER_USER='repl_user',
  MASTER_PASSWORD='SecurePassWord123!',
  MASTER_LOG_FILE='mysql-bin.000001',
  MASTER_LOG_POS=154;

-- 2. Start Services
START SLAVE;

-- 3. Check Status
SHOW SLAVE STATUS\G;

-- 4. Troubleshooting Controls (If needed)
STOP SLAVE;
RESET SLAVE ALL;
```

---

## 🔍 Troubleshooting & Monitoring

| Issue / Symptom | Possible Cause | Resolution |
| :--- | :--- | :--- |
| `Slave_IO_Running: No` | Invalid IP, firewall blocking port 3306, or wrong credentials. | Check connectivity (`telnet 192.168.1.100 3306`), check ufw/firewall status, verify user credentials. |
| `Slave_SQL_Running: No` | Duplicate primary keys, schema mismatch, or execution error. | Check `Last_SQL_Error` in status. Resolve data mismatch or skip error with `SET GLOBAL sql_slave_skip_counter = 1;`. |
| `Seconds_Behind_Master` high | Network latency or heavy write transactions on Master. | Optimize queries, check network throughput, or utilize multi-threaded slave replication (`replica_parallel_workers`). |

---

## 🔒 Security Best Practices

1. **Restrict IP Access:** Do not use `'repl_user'@'%'` in production; explicitly declare the Slave IP address.
2. **Enable TLS/SSL Encryption:** Secure data transmission between Master and Slave over public or untrusted networks:
   ```sql
   CHANGE MASTER TO MASTER_SSL=1;
   ```
3. **Firewall Rules:** Allow incoming traffic on port `3306` only from trusted replica IP addresses:
   ```bash
   sudo ufw allow from 192.168.1.101 to any port 3306
   ```

---

## 📄 References & Video Source

- **Video Tutorial:** [[Tutorial] Mysql Replication in Ubuntu - Realtime Backup database (master - slave)](https://www.youtube.com/watch?v=u8klgz4BU1A&t=628s)
- **Official Documentation:** [MySQL 8.0 Reference Manual - Replication](https://dev.mysql.com/doc/refman/8.0/en/replication.html)
