# nosleep
Keep your laptop running with the lid closed until you hit Ctrl+C.

```bash
chmod +x nosleep
./nosleep
```

- **macOS:** sets `pmset disablesleep 1` (asks for sudo), restores it on exit.
- **Linux:** holds a `systemd-inhibit` lock, released on exit.

Stuck on macOS? `sudo pmset -a disablesleep 0`

Keep your laptop ventilated!
