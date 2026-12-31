# Version 0.2.0 (unreleased)

- **Breaking**: Items are now identified by an `ItemKey` (bus name and object path) instead of a
  bus name.
    - The `event_fn` callback of `Host::process_events` now receives `&ItemKey`.
    - `Host::get_item` and the `item_*` and `menu_*` methods now take `&ItemKey`.
    - `Host::get_all_items` now yields `&ItemKey`.
- **Breaking**: Remove `Item::bus_name`, use `ItemKey::bus_name` instead.
- Support multiple items on the same connection.
- Fix items registered with a well-known bus name.
- `Error::peer` now includes the object path when the error is about a specific item.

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
