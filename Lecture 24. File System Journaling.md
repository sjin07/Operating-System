### 1. Introduction to Journaling (Write-Ahead Logging)
Journaling is a technique designed to maintain file system consistency in the event of a system crash. 
* Before updating file system structures on the disk, a note describing the intended changes is written to a dedicated disk structure called the **log** or **journal**.
* If a crash occurs during a disk write, the system can read the log to replay or skip pending transactions, avoiding the need to scan the entire disk (as with older methods like `fsck`).
* In Linux ext3, the journal is integrated into the file system structure as a dedicated space alongside the standard blocks.

---

### 2. Data Journaling
Data journaling logs both file metadata (e.g., inodes and bitmaps) and the actual user data. 

Write system call is returned when all operations (transactions) are recorded on journal

* **Transaction Structure:** A transaction is enclosed by a Transaction Begin (**TxB**) block and a Transaction End (**TxE**) block, both containing a unique Transaction Identifier (**TID**). -> TID is monotonically increasing
* **The Atomicity Challenge:** Writing all blocks at once is fast but unsafe because the disk may reorder writes. If the TxB and TxE blocks are written before the actual data blocks, a crash would leave a corrupt transaction that appears valid.
* **Two-Step Protocol:** To ensure atomicity, the protocol splits the process:
  1. **Journal Write:** Write the TxB block, metadata, and data blocks to the log.
  2. **Journal Commit:** Once the previous writes are complete, write the TxE block (which must fit in a single, atomically-written 512-byte sector).
  3. **Checkpoint:** Write the pending metadata and data to their final locations on the disk.
* **Recovery:** 
  * If a crash occurs *before* the transaction commits (TxE is not written), the update is skipped.
  * If a crash occurs *after* commit but before checkpointing, the system replays the committed transactions from the log.

---

### 3. Log Optimizations and Management

* **Batching Log Updates:** Writing to the journal for every minor modification creates excessive write traffic. To mitigate this, ext3 groups operations into a **global transaction**, which is written to the disk either when forced by a synchronous request or after a 5-second timeout.
	* Collect all transactions every 5 seconds and make a huge transaction and send it with a bus
	* If `fsync` called, send a global transaction with the current `fsync` transaction to disk immediately -> `fsync` is considerably slow, due to write the accumulated global transaction all
* **Making the Log Finite (Circular Log):** Because the journal has a finite size, it is treated as a circular data structure. 
  * Once transactions are successfully checkpointed, their space must be freed.
  * A **journal superblock** is updated to track the oldest and newest uncheckpointed transactions in the log.
  * The expanded protocol includes a fourth step: **Free** (marking the transaction space as reusable in the journal superblock).

---

### 4. Metadata Journaling (Ordered Journaling)
Writing both data and metadata to the journal means user data is written to disk twice, which reduces performance. **Metadata Journaling** (or ordered journaling) addresses this by only writing metadata to the journal.

* **Write Order:** To prevent the file system from pointing to unwritten "garbage" data after a crash, the protocol enforces a strict sequence:
  1. **Data Write:** Write user data to its final disk location.
  2. **Journal Metadata Write:** Write the transaction begin (TxB) and metadata to the log.
  3. **Journal Commit:** Write the transaction end (TxE) block.
  4. **Checkpoint Metadata:** Write the metadata updates to their final locations.
  5. **Free:** Release the journal space.

In Metadata Journaling, Journal contents (**TxB** and **Metadata** can be written with **Data blocks** simultaneously), but **TxE** must be written after the **data block** is written

---

### 5. Block Reuse and Revoke Records
A complex scenario arises in metadata journaling when a deleted block is quickly reused:
1. Directory `"foo"` is updated (associated with block 1000).
2. Directory `"foo"` is deleted, freeing block 1000.
3. A new file `"foobar"` is created, reusing block 1000 for user data.
4. If a crash occurs and the log is replayed, the system might overwrite the new user data in block 1000 with the old directory metadata from the initial transaction.

**Solution:** Linux ext3 introduces a **revoke record** to the log. During recovery, the system scans for revoke records first, ensuring that any revoked blocks are skipped during replay.
1. Scan the journal and find the revoked data
2. If a data block is revoked (the previous data modification before revoke), it isn't replayed


