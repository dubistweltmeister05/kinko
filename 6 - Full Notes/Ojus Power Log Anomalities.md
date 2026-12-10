[[RhyGen]]

30th Nov - multiple initial runs with no log files
2 Nov - Sudden reset of local_time at row index 333220
3 Nov - Local time abnormality at row index 156100
23rd Nov - row index 332239 and ahead. The time_local decreases. Time local, Log time, and Rx Time has diverged 
## Command to pull logs from the Server to the laptop
```
scp -i ~/.ssh/work-001.pem -r \
ubuntu@52.66.89.140:/data/mode=mqtt/device_id=D05B8C15/date=2026-11-04 \
/home/kshitij.vaze/Desktop/work/logger/logger_0.1/laptop/Ojus_Logs/mode=mqtt/device_id=D05B8C15/

```

