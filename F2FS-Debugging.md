This contains my notes on debugging and understanding some internal performance of F2FS. It includes locking overheads and performance profiling of functions, since I am aiming to increase its performance.

## Write Call Stack

This retrieves and shows the call write stack using `perf`, and is running on 5.19 Kernel without modifications. I don't include all output but only what is important. I include all commands if I ever happen to need them again (which is very likely).

```bash
user@stosys:~$ sudo perf record -F 99 -a --call-graph dwarf  sudo env "NR_FILES=1" "NR_THREAD=1" ${FIO_HOME}/fio src/f2fs-zns-workloads/f2fs-multi-stream/jobs/f2fs_single_stream.fio
user@stosys:~$ sudo perf report

    32.14%     0.00%  kworker/u22:2-e  [kernel.kallsyms]           [k] ret_from_fork
            |
            ---ret_from_fork
               kthread
               worker_thread
               process_one_work
               wb_workfn
               wb_do_writeback
               wb_writeback
               __writeback_inodes_wb
               writeback_sb_inodes
               __writeback_single_inode
               do_writepages
               f2fs_write_data_pages
               __f2fs_write_data_pages
               |
                --31.97%--f2fs_write_cache_pages
                          |
                          |--29.07%--f2fs_write_single_data_page
               f2fs_write_data_pages
               __f2fs_write_data_pages
               |
                --31.97%--f2fs_write_cache_pages
                          |
                          |--29.07%--f2fs_write_single_data_page
                          |          |
                          |           --27.08%--f2fs_do_write_data_page
                          |                     |
                          |                     |--14.29%--f2fs_outplace_write_data
                          |                     |          |
                          |                     |          |--11.11%--do_write_page
                          |                     |          |          |
                          |                     |          |          |--4.02%--f2fs_allocate_data_block
                          |                     |          |          |          |
                          |                     |          |          |          |--1.13%--update_sit_entry
                          |                     |          |          |          |          |
                          |                     |          |          |          |           --0.51%--f2fs_usable_zone_blks_in_seg
                          |                     |          |          |          |
                          |                     |          |          |           --0.82%--locate_dirty_segment
                          |                     |          |          |                     |
                          |                     |          |          |                      --0.53%--__locate_dirty_segment
                          |                     |          |          |
                          |                     |          |          |--3.63%--f2fs_submit_page_write
                          |                     |          |          |          |
                          |                     |          |          |           --0.66%--__wake_up
                          |                     |          |          |                     __wake_up_common_lock
                          |                     |          |          |
                          |                     |          |           --1.25%--f2fs_update_device_state.part.0
                          |                     |          |                      --0.97%--f2fs_set_dirty_device
                          |                     |          |                                |
                          |                     |          |                                 --0.70%--__add_ino_entry
                          |                     |          |                                           |
                          |                     |          |                                            --0.68%--radix_tree_lookup
                          |                     |          |          |                      --0.53%--__locate_dirty_segment
                          |                     |          |          |
                          |                     |          |          |--3.63%--f2fs_submit_page_write
                          |                     |          |          |
                          |                     |          |          |--3.63%--f2fs_submit_page_write
                          |                     |          |          |          |
                          |                     |          |          |           --0.66%--__wake_up
                          |                     |          |          |                     __wake_up_common_lock
                          |                     |          |          |
                          |                     |          |           --1.25%--f2fs_update_device_state.part.0
                          |                     |          |                     |
                          |                     |          |                      --0.97%--f2fs_set_dirty_device
                          |                     |          |                                |
                          |                     |          |                                 --0.70%--__add_ino_entry
                          |                     |          |                                           |
                          |                     |          |                                                      __radix_tree_lookup
                          |                     |          |
                          |                     |          |--1.89%--f2fs_update_data_blkaddr
                          |                     |          |          f2fs_update_extent_cache
                          |                     |          |          |
                          |                     |          |           --1.29%--f2fs_update_extent_tree_range
                          |                     |          |                     |
                          |                     |          |                      --0.68%--__try_merge_extent_node
                          |                     |          |                                _raw_spin_unlock
                          |                     |          |                                __raw_callee_save___pv_queued_spin_unlock
                          |                     |          |
                          |                     |           --1.05%--f2fs_update_extent_cache
                          |                     |
                          |                     |--5.91%--f2fs_get_dnode_of_data
                          |                     |          |
                          |                     |           --4.66%--__get_node_page
                          |                     |                     |
                          |                     |                      --4.28%--__get_node_page.part.0
                          |                     |                                |
                          |                     |                                |--3.23%--pagecache_get_page
                          |                     |                                |          |
                          |                     |                                |           --2.56%--__filemap_get_folio
                          |                     |                                |
                          |                     |                                 --0.82%--read_node_page
                          |                     |
                          |                     |--3.97%--set_page_writeback
                          |                     |          __folio_start_writeback
                          |                     |          |
                          |                     |          |--1.31%--__lock_text_start
                          |                     |          |          __raw_spin_lock_irqsave
                          |                     |          |
                          |                     |          |--0.61%--_raw_spin_unlock_irqrestore
                          |                     |          |
                          |                     |           --0.52%--mod_lruvec_page_state
                          |                     |
                          |                      --1.07%--f2fs_put_dnode
                          |
                           --1.82%--clear_page_dirty_for_io
                                     |
                                      --1.72%--folio_clear_dirty_for_io
```

## Lock Tracing

When debugging kernel code we often need to see contention points for used locks (semaphores, mutexes, etc.). This can easily be done with the builtin kernel lock statistics. These collect information on acquisition times, holding times, and much more. Usage is as follows:

```bash
# Enable lock stats
root@stosys:/home/user# echo 1 >/proc/sys/kernel/lock_stat

# Get stats with cat/less/head etc.
root@stosys:/home/user# less /proc/lock_stat

# Reset the collected stats
root@stosys:/home/user# echo 0 > /proc/lock_stat
```

### F2FS Locks

For this I was aiming to find the lock contention in F2FS.

```bash
root@stosys:/home/user# cat /proc/lock_stat
lock_stat version 0.4
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                              class name    con-bounces    contentions   waittime-min   waittime-max waittime-total   waittime-avg    acq-bounces   acquisitions   holdtime-min   holdtime-max holdtime-total   holdtime-avg
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

                   &sit_i->sentry_lock-W:         28947          29899           0.37        2328.21       52349.85           1.75         298612        1645646           7.78       22642.31    25385096.11          15.43
                   &sit_i->sentry_lock-R:        294411         295684           0.34       23248.61    10440268.71          35.31         298590        8884282           0.24        2549.24     6281300.20           0.71
                   ---------------------
                     &sit_i->sentry_lock         295684          [<000000006b55714e>] check_valid_map+0x48/0xd0
                     &sit_i->sentry_lock          29899          [<0000000031c14c65>] f2fs_allocate_data_block+0x16b/0x1470
                   ---------------------
                     &sit_i->sentry_lock         294283          [<0000000031c14c65>] f2fs_allocate_data_block+0x16b/0x1470
                     &sit_i->sentry_lock          31300          [<000000006b55714e>] check_valid_map+0x48/0xd0

.............................................................................................................................................................................................................................

                        &sbi->writepages:             0              0           0.00           0.00           0.00           0.00             16            185          10.60      701811.59    81002308.82      437850.32

.............................................................................................................................................................................................................................
```
