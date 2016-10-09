# Overview

The persisten data of this application contain the data related to the Application, Connection and Filter rule. Therefore, there are three table to store these data.

# E-R diagram

![](https://github.com/ddcv/Fall2016_InfoSecProject/blob/master/doc/ER%20Diagram.png)

# Relation Model

Application(<u>id</u>, name)

Connection(<u>id</u>, time, date, content, sensitive, appid, ruleid)

Rule(<u>id</u>, ipaddr, ipowner, action)

# SQL

