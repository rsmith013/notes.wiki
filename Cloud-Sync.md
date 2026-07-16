https://rclone.org/

Really useful tool for syncing data between clouds

e.g.

Set up remotes using rclone config, works with loads of providers
```bash
rclone config
```

```bash
rclone sync remote1:<bucket_name> remote2:<bucket_name> --progress --transfers=16 --checkers=16
```
Syncs data from src to dst, including deleting missing files, showing progress with 16 parallel transfers and 16 parallel checker threads.