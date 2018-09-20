If the ingest server was not reachable on ingest, the recording is stuck on "failed ingest" in pyca. To retry the ingest, you currently have to manually edit the status for the recorded event in the database. When using the default sqlite, you can do this as such:

```
$ sqlite3 <location of pyca.db>

sqlite> UPDATE recorded_event SET status = 4 WHERE status = 6;
```

The ingest service should pick up these events on the next loop iteration and try to upload them again.

Note that with this method, you will reingest _all_ events. If you only want to reingest a specific event, you need to find the correct `uid` for that event (`SELECT uid, title FROM recorded_event` and search manually) and specify this:

```
sqlite> UPDATE recorded_event SET status = 4 WHERE uid = <uid>;
```
