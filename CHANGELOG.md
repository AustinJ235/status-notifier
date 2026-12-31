# Version 0.1.3 (12-31-26)

- Undo breaking change introduced in `0.1.2` in `Host::process_events`. The `event_fn` callback
  receives a `String` again, instead of a `&String`.

# Version 0.1.2 (12-30-26) (yanked)

- Fix panic when an item registers with an object path instead of a bus name. (Credit to @gennyble)
- Fix panics caused by invalid bus names, object paths and menu paths.
- Support items at object paths other than `/StatusNotifierItem`.
- Support external watchers that send the bus name and object path combined.
- The built-in watcher now includes the object path in its signals and registered items.

# Version 0.1.1 (09-30-26)

- Fix pixmap parsing during `StatusNotifierItem` signals.

# Version 0.1.0 (08-30-26)

- Initial release.
