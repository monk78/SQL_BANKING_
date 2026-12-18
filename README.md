# SQL Banking: Fund Transfer

A Java console program that transfers money between accounts at two banks, **SBI** and **PNB**, which are stored as tables in a MySQL database. It uses JDBC.

![Java](https://img.shields.io/badge/Java-JDBC-orange)
![MySQL](https://img.shields.io/badge/DB-MySQL-4479A1)

## What it does

When the program starts, it shows a menu with four kinds of transfer:

| Option | Transfer | IFSC check |
|---|---|---|
| 1 | SBI → SBI | No |
| 2 | SBI → PNB | Yes |
| 3 | PNB → PNB | No |
| 4 | PNB → SBI | Yes |

For each transfer, the program:

1. Asks for the sender's name and ID, the amount, and the receiver's ID and name. Transfers between the two banks also ask for an IFSC code and bank name.
2. For transfers between the banks, checks that the IFSC code and bank name appear in the `ifsccode` table.
3. Finds the sender by name and ID, and stops with "insufficient balance" if they don't have enough money.
4. Finds the receiver, adds the amount to their balance, and subtracts it from the sender's balance with `PreparedStatement` updates.

## Database setup

The program connects to `jdbc:mysql://127.0.0.1:3306/fundtransfer` as user `root` with password `1234`. To use other settings, change the `DriverManager.getConnection(...)` line in `SqlBanking.java`.

```sql
CREATE DATABASE fundtransfer;
USE fundtransfer;

CREATE TABLE sbi      (id INT PRIMARY KEY, name VARCHAR(50), amount INT);
CREATE TABLE pnb      (id INT PRIMARY KEY, name VARCHAR(50), amount INT);
CREATE TABLE ifsccode (ifsc VARCHAR(20), bankname VARCHAR(20));

-- Sample data
INSERT INTO sbi VALUES (1, 'varun', 5000), (2, 'abhay', 3000);
INSERT INTO pnb VALUES (1, 'rahul', 4000), (2, 'amit', 2000);
INSERT INTO ifsccode VALUES ('SBIN0001', 'sbi'), ('PUNB0001', 'pnb');
```

## Running it

You need a JDK and [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/).

```bash
javac SqlBanking.java
java -cp .:mysql-connector-j.jar SqlBanking      # on Windows, use ; instead of :
```

> The program loads the old `com.mysql.jdbc.Driver` class. Connector/J 8 and later still accept it, with a deprecation warning. The new class name is `com.mysql.cj.jdbc.Driver`.

## Known issues

This is a learning project, and its logic has some bugs:

- **Option 2 (SBI → PNB):** the receiver's new balance is calculated from the *sender's* row (`rs1`) instead of the receiver's (`rs2`).
- **Option 4 (PNB → SBI):** `valid1` starts as `true`, so the IFSC check never stops a transfer.
- **No database transaction.** The debit and the credit are two separate updates, so a failure between them can lose money. Running both inside `conn.setAutoCommit(false)` … `commit()` would fix this.
- **Errors are hidden.** The `catch` block is empty, so any SQL error exits without a message.
- The connection is closed inside the loop as soon as a transfer succeeds.
