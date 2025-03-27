EnderDB is just a name for it that fits in with Minecraft, but it's basically just a binary sorted database.  It's format for how info is saved is custom to minimize array query duration.  The entire time while coding this I had two words in my head that directed development: speed and safety.  The description shares some of the features of this database but the ones shared are only the large impactful features that happen to have some great buzzwords.  

### The Storage Model
Each unique entry into the database is represented as a compound key formatted like this:  

`($scope[$frequency]~$serializedItemstack~$count)`

**$scope** would be `global_` `private_<UUID>` or `team_<OwnerUUID>`
**$frequency** would be the integer representing "channels"

**$serializedItemstack** is the NBT-Serialized Item that is stored

**$count** is the 64-bit long and can hold up to 9 quintillion items

The scope and frequency are combined as a string prefix for faster prefix-based indexing. This reduces the need for nested maps or compound key expansion during lookup, and greatly simplifies fast tight-range scans.

### The Ram Cache
At runtime, the database is loaded into ram into a `ConcurrentSkipListMap<AEKey, StoredEntry>`.

**Why ConcurrentSkipListMap?** 

Well it's a sorted, thread safe, and log-time scalable map with performance similar to a TreeMap.  The less time we can spend sorting, or seeking, or parsing the better.  There was an iteration where I stored the itemstack in the map but I ended up having 500ms+ bottlenecks waiting for `ItemStack.parse(string)` to process and that is just not good enough.  We need to be at or under 50ms for 99% of use cases.  One of the most expensive operations in Minecraft is `ItemStack.parse(string)` which repeatedly parses the string to try and match it to an item.  Sorting through all items registered.  This only happens to the database once on world join or server start loading from the database into memory.  The small operations of inserting or removing items are negligible.  This was hit the hardest by Applied Energistics 2's `getAvailableStacks()`.  This seemed to call the method multiple times per second, and when you're converting 1 million records, it eats operations for breakfast causing massive latency.  So to mitigate parsing multiple times per second, we store the AEItemKey which has the already seeked itemstack lazily loaded into the map.  This allows the database to almost never tough `ItemStack.parse()` at all except on world load and input/output operations.  


### The WAL

The database uses a rotating write-ahead log (WAL) to persist all changes to disk before being applied to the in-memory database.  This ensures durability and crash safety while allowing write processes at high speed without immediate full database commits.  I set a file size limit for each WAL file at 5MB, and shouldn't ever make a second WAL file unless there is some catastrophic error with the database bin file.  But the rotation is there for the "just in case".  Items are appended to the WAL, and then are batch drained into the database by a background thread.  This background thread is dynamic depending on how busy the system is.  If you arent adding any items it wont write to the database, but if you're dumping millions of items a second into it, it will dump to the database up to as fast as every second. These flushes are set to dump between 1-60 seconds, and can be batch written to the database to minimize database interaction.  Every record that is added to the WAL is checksum'd with CRC32 to verify that the record got written in properly.  Once all this is done, it adds the record change to the in memory map.  Old WAL files are replayed and deleted if there is any remaining data on world load.  Even if the server crashes before writing to the database all the queued data can be replayed on restart to preserve the interactions.

### Why not use an existing database?

Initially this was the intention.  I looked at multiple providers like SQLite, RocksDB, LevelDB, Json, and many many others.  I ultimately decided I wanted to have very tight control over the database down to how it's stored and seeked.  Most also had high overhead and compiling a JIJ with RocksDB in particular pushed the compiled jar over 100MB- not good enough.  The benefit for this is the small footprint of the database and dependencies and the native environment.  I could change anything about the database when I needed to in it's development cycle.  

### Migration Support

I released the mod initially with just the global scope, and 300 people downloaded it.  Even though it's not guaranteed that they all installed and started putting items into these disks I would never leave them stranded like this.  On startup, the database will migrate all existing records to a proper global format and the commit it back to the database.  Ideally I leave this functionality in for a few versions then remove after 6 months or so.

### Limitations by Design

The goal for this database is speed and safety.  Speed will always be an issue with any database, but especially this one since it **HAS** to run on Java.  In the initial release I had type limits to the thousands.  In fact the formula was 2^k-1.  The 256k drive had over 16,000 types.  It was a golden age for like 48 hours.  Type limits have significantly dropped for gameplay mechanics.  I don't think it's fair to just outclass every other drive for almost nothing cost drives.  So now the type limit per drive only goes up to 255 on the 256k drive.  It basically got a *1/60th increase to storage!












