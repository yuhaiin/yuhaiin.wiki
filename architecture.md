```
        single instance
  +-----+
  | gui |
  +-----+
    ^
    | grpc
    v
+--------+    create     +----------+
| server | ------------> | lockfile |
+--------+  write host   +----------+
      ^                         ^
      | open gui                | check lockfile is locked
      | and exit new process    |         and
+--------------------+          | get already running grpc server host
| new gui and server |----------+
+--------------------+
```