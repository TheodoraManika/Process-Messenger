# Process-Messenger

Author: Theodora Manika

## Description

`Process-Messenger` is a small educational message-passing system between processes, built on **shared memory** and **semaphores**. Several processes can create or join "dialogues", send and read messages, and end dialogues. It is written in C and runs on Linux and macOS.

## Project structure

- `src/`: C source of `main`
- `include/`: headers
- `modules/`: C source modules
- `bin/`: built executable (`chat_app`)
- `obj/`: object files (`.o`)
- `Makefile`: build rules

## Build and run

```bash
make clean
make
make run
```

## Shared-memory design

The shared memory holds the `Dialogue` and `Message` structures together with bookkeeping fields:

- `SharedMemory`
  - `Dialogue dialogues[MAX_DIALOGUES]`
    - `id`: unique dialogue identifier
    - `participants`: number of active participants
    - `active`: 1 if the dialogue is in use
  - `Message messages[MAX_MESSAGES]`
    - `dialogue_id`: the dialogue the message belongs to
    - `sender_pid`: PID of the sender
    - `payload[MAX_MSG_LEN]`: message text
    - `readers_count`: how many participants have read it
    - `is_free`: 1 if the slot is free
    - `sequence_num`: increasing number that fixes message order
  - `int active_app_count`: number of connected processes
  - `long global_seq_counter`: global sequence counter

## Synchronization

To avoid race conditions, access to the shared memory is protected by a binary semaphore (a `sem_t` inside the shared memory on Linux, a named semaphore on macOS). Every function that reads or writes shared memory acquires the semaphore first and releases it afterwards:

1. `sem_wait(mutex)` before touching shared memory
2. update the structures (add a message, change participants, and so on)
3. `sem_post(mutex)` when done

## Main flows

1. **Startup:** the process connects to shared memory (`shm_open`/`mmap`) and the semaphore. If it is the first process (`active_app_count == 0`), it initializes all structures. It then increments `active_app_count`.
2. **Create a dialogue:** the user gives a `dialogue_id`. The process finds a free `Dialogue` slot, sets `id`, `active = 1` and `participants = 1`.
3. **Join a dialogue:** find the dialogue by `id` and increment `participants`.
4. **Send a message:** find a free message slot and fill in `dialogue_id`, `sender_pid`, `payload`, `sequence_num = ++global_seq_counter`, `readers_count = 0` and `is_free = 0`.
5. **Read a message:** scan `messages[]` for the current dialogue with `sequence_num > last_read_seq`, read the payload and increment `readers_count`. When `readers_count >= participants - 1`, the slot is freed.
6. **Terminate a dialogue:** when a user sends the special `TERMINATE` message, the dialogue slot is reset and all its messages are freed. Other participants detect `TERMINATE` and return to the menu.
7. **Exit:** the process decrements `participants` and `active_app_count`. The last process to exit removes the shared objects (`shm_unlink`, `sem_unlink`, or `shmctl(IPC_RMID)`, depending on the platform).

## Troubleshooting

- **"ID exists!" after terminating a dialogue:** some process still holds the slot. Close all instances (`pkill -f chat_app`).
- **Shared memory or semaphore connection errors:** check permissions and that no stale objects with the same name exist.
