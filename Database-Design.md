# Overview

The persisten data of this application contain the data related to the Application, Connection and Filter rule. Therefore, there are three table to store these data.

# E-R diagram

![](https://github.com/ddcv/Fall2016_InfoSecProject/blob/master/doc/ER%20Diagram.png)

# Relation Model

Application(<u>id</u>, name, description)

Connection(<u>id</u>, cTime, content, sensitive, appId, ruleId)

Rule(<u>id</u>, ipAddr, ipOwner, action)

# SQL

```sql
CREATE TABLE Application (id INTEGER PRIMARY KEY AUTOINCREMENT,
							name TEXT,
							description TEXT)

CREATE TABLE Rule (id INTEGER PRIMARY KEY AUTOINCREMENT,
							ipAddr TEXT,
							ipOwner TEXT,
							action INTEGER)

CREATE TABLE Connection (id INTEGER PRIMARY KEY AUTOINCREMENT,
							cTime DATETIME DEFAULT CURRENT_TIMESTAMP,
							content TEXT,
							sensitive INTEGER NOT NULL,
							FOREIGN KEY (appId) REFERENCES Application(id),
							FOREIGN KEY (ruleId) REFERENCES Rule(id)
);
```

## In Rule table:

Rule.action == 0: Deny

Rule.action == 1: Accept

## In Connection table:

Connection.sensitive == 0: connection contains sensitive data

Connection.sensitive == 1: connection doesn't contain sensitive data