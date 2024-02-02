## Check Agent ID in Wazuh Dashboard

example. ID=025 

```sqlite3 /var/ossec/queue/db/global.db "SELECT OS_NAME, OS_MAJOR FROM AGENT WHERE ID = 025;"```

**openSUSE Leap|15**

## Edit ossec.conf

```
vi /var/ossec/etc/ossec.conf
```

```
<provider name="suse">
    <enabled>yes</enabled>
    <os allow="OpenSUSE Leap-15">15-server</os>
    <update_interval>1h</update_interval>
</provider>
```