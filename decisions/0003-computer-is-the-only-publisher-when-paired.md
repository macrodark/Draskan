# 0003. The computer is the only publisher when a device is paired

**Status:** accepted

**Context.** Two devices that can both post to X at the same moment would split the lock, the counter and the heavy media. The computer is the natural place to keep large originals.

**Decision.** Once a computer is paired, it is the only publisher to X. A Publish action on the iPhone is carried out by the computer, after the post (and any missing media) has reached it. If no computer is paired, the iPhone publishes itself.

**Consequences.** Publishing from the iPhone while paired requires the computer to be reachable. Heavy media can stay on the computer; the iPhone keeps thumbnails and light copies. The shared lock and the counters have a single owner. A [known issue](../testing/README.md#known-issues) in the unpaired iPhone publisher (mixed photos and videos) does not apply to the paired path.
