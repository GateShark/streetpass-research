# Lessons

Each point below is backed by our app's source, logs from testing on our own hardware, or analysis of CECD 11.17.

## The HOME Menu green dot
- **The dot comes from MBoxInfo flags.** The green dot for our box (CEC ID `0FF5A700`) comes from MBoxInfo bytes `0x40`–`0x43` (the unread and new flags). Setting those four bytes to `00000000` and leaving every other MBoxInfo byte unchanged clears the dot. Read the data back afterward to confirm the write. See [GREEN_DOT.md](GREEN_DOT.md).
- **Run the clear automatically.** At first our clear only ran from a manual debug action, so the dot stayed lit. The working fix runs the clear from the normal poll loop.
- **Clear only when CECD is idle, and re-arm it on new mail.** The poll loop starts a clear only when `GetCecdState` reports state 1 (idle). It never waits on the UI thread. If the clear fails or CECD is busy, the poll retries it next time. New inbox mail re-arms the clear until one succeeds. If you only clear once, mail that arrives while CECD is busy leaves the dot stuck.
- **Clearing the flags is not clearing the inbox.** Deleting processed messages is a separate step. See [INBOX.md](INBOX.md).

## Full inbox
- **Delete processed inbox messages.** CECD does not evict old messages for you. Our title read messages and cleared the MBoxInfo new-data flags, but never deleted the messages. With inbox `max_num_messages` = 10 and `send_method` 0 (EXCHANGE), after the 10th pass on one console, exchanges stopped in both directions for about two weeks, even though the other console had one free slot. Other titles on the same consoles kept exchanging. Reinstalling the CIA did not help, because the box lives in CECD's NAND data.
- **A full inbox is skipped for the whole exchange.** From analysis of CECD 11.17: when building the list of boxes for an exchange, for `send_method` 0 or 1, if inbox `num_messages` >= `max_num_messages` or `box_size` >= `max_box_size`, the box is skipped entirely, so that title neither sends nor receives. `send_method` 3 instead falls back to send-only (2).
- **Delete, then rewrite BoxInfo.** Delete each processed message only after its contents are durably saved by the app. Use CECD Delete (command 0x08) on the inbox message path with `is_outbox` = false and the 8-byte message id. Treat `0xC8804470` (not found) as already gone. On real CECD, Delete removes the message file but leaves the entry in the inbox BoxInfo. Rewrite BoxInfo without the removed entries, recomputing `num_messages`, `file_size` (`0x20` + n*`0x70`) and `box_size`, and keep the max fields. Use a write that truncates (OpenAndWrite), read it back to verify length and contents, then commit (SetData option 5). Do this only while CECD is idle and no other thread is using the session. If interrupted between Delete and rewrite, prune entries whose message is not found on the next pass. Don't detect new mail only by an increase in inbox count, since the count returns to 0 after clearing. Have a policy so invalid or unsupported messages can't fill the box either. See [INBOX.md](INBOX.md).
- **Hardware result (2026-12-30).** The inbox was confirmed at 10/10 and was cleared to 0/10 with the app's saved history intact, and it stayed clear across a relaunch. A live exchange after clearing has **not** been tested yet.

## CECD states and busy handling
- **States:** 1 is idle. 4 means CECD is searching or busy. While CECD searches it locks the box files, and box access returns `C8A10BF0`. Treat that as "busy, try again later", not as a failure.
- **Writes and commits happen only when CECD is idle.** Check that CECD is idle again right before each write and before the commit. Our clear routine waits up to about 1 s for idle and skips the write if CECD is still busy.
- **Commit your changes.** Box changes are saved only after SetData option 5 runs while CECD is idle.
- **Don't Stop the service just to get access.** Our normal paths never call Stop. The one exception is a deliberate user action, and that path always waits for idle afterward.

## Packaging
- **The CIA micro version is 4 bits.** The micro field only holds 0–15. Plan your version numbers around that limit.
