# Welcome to the like2015 wiki!

This repository contains some codes (interfaces and implementations) I like in the year 2015. They are relatively mature that satisfying my existing needs. Therefore, they should be simple, practical and efficient in some senses.

## `atomic_shared_ptr\<T\>` (and `atomic_weak_ptr\<T\>`)

Prevailing implementations of `atomic_shared_ptr\<T\>` use spin-lock and mutex for exclusive access. My implementation (`like::atomic_shared_ptr\<T\>`) is to use shared-lock for reader access (1 LOCK-prefix instruction is used to acquire a lock) and lock-synchronization for writer access (no LOCK-prefix instruction is used). With less locked time and fewer LOCK-prefix instructions. It should be better than most implementations today.
