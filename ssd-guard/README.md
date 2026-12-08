# ssd-guard

**Problem:** detect a hot NVMe drive and notify the desktop before sustained heat or throttling becomes a problem.

**How it works:** reads SMART temperature and throttle counters every 10 seconds, keeps a short in-memory runtime log and a change-oriented disk log, updates a small current-reading file, and sends desktop notifications. It needs `smartctl`, `awk`, `runuser`, `notify-send`, and a root service. The default device settings are `/dev/sda` and `sntjmicron`; override them with `SSD_GUARD_DEVICE` and `SSD_GUARD_DEVICE_TYPE` for a different drive. The notification user defaults to the service invoker; set `SSD_GUARD_USER` in the service if needed.

**Install:** review the device and user settings, install as `/usr/local/sbin/ssd-guard` with root ownership and executable permissions, then run it from a root system service.

**Undo:** stop and disable that service, then remove the installed script and its runtime/log files if no longer needed.
