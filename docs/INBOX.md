# Clearing the CECD inbox

Homebrew must delete processed messages from its own inbox. CECD does not evict old messages for you. Reading a message and clearing the MBoxInfo new-data flags leaves the message in the box.

## What we saw
Our title uses inbox `max_num_messages` = 10 and `send_method` 0 (EXCHANGE). It read incoming messages and cleared the MBoxInfo new-data flags, but never deleted the messages. After the 10th pass on one console, exchanges stopped in both directions for about two weeks, even though the other console had one free slot. Other titles on the same consoles kept exchanging. Reinstalling the CIA did not help, because the box lives in CECD's NAND data.

## Why a full inbox stops exchanges
From analysis of CECD 11.17: when CECD builds the list of boxes for an exchange, for `send_method` 0 or 1, if inbox `num_messages` >= `max_num_messages` or `box_size` >= `max_box_size`, the box is skipped entirely. That title then neither sends nor receives. `send_method` 3 instead falls back to send-only (2).

## Safe clear
1. **Save first, then delete.** Delete each processed message only after its contents are durably saved by the app.
2. **Delete the message.** Use CECD Delete (command 0x08) on the inbox message path with `is_outbox` = false and the 8-byte message id. Treat `0xC8804470` (not found) as already gone.
3. **Rewrite Inbox BoxInfo.** On real CECD, Delete removes the message file but leaves the entry in the inbox BoxInfo. Rewrite BoxInfo without the removed entries. Recompute `num_messages`, `file_size` (`0x20` + n*`0x70`) and `box_size`, and keep the max fields. Use a write that truncates (OpenAndWrite), read it back to verify length and contents, then commit (SetData option 5).
4. **Idle, and one user of the session.** Do this only while CECD is idle and no other thread is using the session.
5. **Make it resumable.** If the run is interrupted between Delete and the BoxInfo rewrite, prune entries whose message is not found on the next pass.
6. **Don't detect new mail only by an increase in inbox count.** After clearing, the count returns to 0. Have a policy so invalid or unsupported messages can't fill the box either.

Clearing the green-dot flags is a separate step; see [GREEN_DOT.md](GREEN_DOT.md). Only ever touch your own box.

## Hardware result (2026-12-30)
The inbox was confirmed at 10/10 and was cleared to 0/10 with the app's saved history intact, and it stayed clear across a relaunch. A live exchange after clearing has **not** been tested yet.
