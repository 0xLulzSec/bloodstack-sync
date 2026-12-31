# Example

```blood
namespace bloodstack_sync

// Example: two replicas edit while one is offline, then reconnect and
// converge. The concurrent title edit is recorded as a conflict and the
// deterministic last-writer-wins winner is shown on both sides.

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let phone = Replica.new("phone")
    let laptop = Replica.new("laptop")

    let _ = phone.put("title", "Trip notes")
    let _ = exchange(mut phone, mut laptop)
    std.sys.Stdio.write_out("synced title=${laptop.get("title") ?? ""}\n")?

    // Phone goes offline and keeps working; laptop edits the same key.
    phone.set_online(false)
    let _ = phone.put("title", "Trip notes (phone)")
    let _ = phone.put("packing", "passport, charger")
    let _ = laptop.put("title", "Trip notes (laptop)")
    std.sys.Stdio.write_out("offline pending=${phone.pending_count()} laptop title=${laptop.get("title") ?? ""}\n")?

    // Reconnect: one exchange round moves both deltas.
    phone.set_online(true)
    let stats = exchange(mut phone, mut laptop)
    std.sys.Stdio.write_out("exchange applied=${stats.applied} conflicts=${stats.conflicts}\n")?
    std.sys.Stdio.write_out("phone title=${phone.get("title") ?? ""} packing=${phone.get("packing") ?? ""}\n")?
    std.sys.Stdio.write_out("laptop title=${laptop.get("title") ?? ""} packing=${laptop.get("packing") ?? ""}\n")?
    std.sys.Stdio.write_out("phone pending=${phone.pending_count()} clock=${phone.clock().encode()}\n")?

    // The same delta as JSON, the form a network transport would carry.
    let wire = encode_batch(phone.make_delta_batch(VectorClock.new()))
    std.sys.Stdio.write_out("wire bytes=${wire.len()}\n")?
}
```

Run it with `blood run` from this `examples/` directory (the example is its own workspace member; the library package has no entry point).
