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
root@stosys:/home/user# echo 1 > /proc/sys/kernel/lock_stat

# Get stats with cat/less/head etc.
root@stosys:/home/user# less /proc/lock_stat

# Reset the collected stats
root@stosys:/home/user# echo 0 > /proc/lock_stat
```

### F2FS Locks

For this I was aiming to find the lock contention in F2FS. Identifying if there are particular parts that can be parallelized with multiple locks. **Note,** this is run on a debug kernel with qemu `-kernel`, hence times are increased as a result of all the kernel debugging tools (kasan, etc.). I grep for the F2FS related locks to only see what is needed. For convenience I also pasted the column information of `lock_stat`, these are not actually part of the output (get them with `head -5 /proc/lock-stat`)

```bash
root@stosys:/home/user# cat /proc/lock_stat | grep -E "f2fs|sbi"
lock_stat version 0.4
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                              class name    con-bounces    contentions   waittime-min   waittime-max waittime-total   waittime-avg    acq-bounces   acquisitions   holdtime-min   holdtime-max holdtime-total   holdtime-avg
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                      &sbinfo->stat_lock:             0              0           0.00           0.00           0.00           0.00            807           1604           0.00          17.69        1871.83           1.17
                          f2fs_stat_lock:             0              0           0.00           0.00           0.00           0.00              2              2          10.99          23.21          34.20          17.10
                &sbi->gc_thread->fggc_wq:             0              0           0.00           0.00           0.00           0.00              1              1          12.71          12.71          12.71          12.71
                         &sbi->s_es_lock:             0              0           0.00           0.00           0.00           0.00            548           6170           0.60          67.83        6235.81           1.01
                      &sbi->s_error_lock:             0              0           0.00           0.00           0.00           0.00              1              2           6.66          15.78          22.44          11.22
   (work_completion)(&sbi->s_error_work):             0              0           0.00           0.00           0.00           0.00              0              1          15.33          15.33          15.33          15.33
                         &sbi->s_md_lock:             0              0           0.00           0.00           0.00           0.00             42            362           0.54         179.06        1160.92           3.21
              &sbi->s_writepages_rwsem-R:             0              0           0.00           0.00           0.00           0.00              0            142           0.91      203262.41     2648529.92       18651.62
                     &sbi->s_orphan_lock:             0              0           0.00           0.00           0.00           0.00             45            260           1.26         226.80        1601.61           6.16
                    &sbi->s_mb_rb_lock-W:             0              0           0.00           0.00           0.00           0.00             34            284           0.69          23.42         883.14           3.11
                    &sbi->s_mb_rb_lock-R:             0              0           0.00           0.00           0.00           0.00              0             33           1.95          91.32         369.12          11.19
 &sbi->s_mb_largest_free_orders_locks[-W:             0              0           0.00           0.00           0.00           0.00             82            481           0.58          23.76        1244.79           2.59
 &sbi->s_mb_largest_free_orders_locks[-R:             0              0           0.00           0.00           0.00           0.00              4              6           2.60         277.55         378.96          63.16
                           &sbi->fs_lock:             0              0           0.00           0.00           0.00           0.00              6             33           1.76          49.70         261.42           7.92
                          &sbi->wq_mutex:             0              0           0.00           0.00           0.00           0.00              3              3          28.37         278.69         341.32         113.77
                        &sbi->pipe_mutex:             0              0           0.00           0.00           0.00           0.00              1              1         568.39         568.39         568.39         568.39
                    &sbi->streammap_lock:             0              0           0.00           0.00           0.00           0.00             10         888295           0.54        9988.61      878088.06           0.99
                     &sbi->cp_global_sem:             0              0           0.00           0.00           0.00           0.00              3              7           6.80       76201.81      211121.16       30160.17
                          f2fs_list_lock:             0              0           0.00           0.00           0.00           0.00              2              2           7.73          16.19          23.92          11.96
     &sbi->gc_thread->gc_wait_queue_head:             0              0           0.00           0.00           0.00           0.00              2              9           0.64          26.58         106.83          11.87
                         &sbi->stat_lock:             0              0           0.00           0.00           0.00           0.00              3           3100           1.44         125.66       29078.60           9.38
                        &sbi->cp_rwsem-W:             0              0           0.00           0.00           0.00           0.00              2              6          49.19       72815.29      201048.87       33508.15
                        &sbi->cp_rwsem-R:             0              0           0.00           0.00           0.00           0.00              1         727475          23.57      295129.33    25022018.61          34.40
                     &sbi->inode_lock[i]:             0              0           0.00           0.00           0.00           0.00             17        1061212           0.61       18825.87     1511237.34           1.42
                  &sbi->extent_tree_lock:             0              0           0.00           0.00           0.00           0.00              1              3          20.98         666.96         768.99         256.33
                         &sbi->sb_lock-R:             0              0           0.00           0.00           0.00           0.00              1              1          71.76          71.76          71.76          71.76
                     &sbi->node_change-W:             0              0           0.00           0.00           0.00           0.00              4              5          42.46       65446.82      116854.61       23370.92
                     &sbi->node_change-R:             0              0           0.00           0.00           0.00           0.00              6         729018           2.50      255611.36     7424454.12          10.18
                           &sbi->gc_lock:             0              0           0.00           0.00           0.00           0.00              2              5          32.57       76386.93      166590.74       33318.15
                        &sbi->writepages:             0              0           0.00           0.00           0.00           0.00              6            107       33947.06     4954863.85    32015180.80      299207.30
          &sbi->rr_active_stream_lock[i]:             0              0           0.00           0.00           0.00           0.00             11         729688           0.63       21137.25      655410.41           0.90
            &sbi->write_io[i][j].io_lock:             0              0           0.00           0.00           0.00           0.00             11        2189064           0.63       23164.41     2061565.93           0.94
         &sbi->write_io[i][j].io_rwsem-W:             0              0           0.00           0.00           0.00           0.00             28         731388           0.54       50951.26     3442669.97           4.71
         &sbi->write_io[i][j].io_rwsem-R:             0              0           0.00           0.00           0.00           0.00             12            324           0.64          27.19         359.96           1.11
                          &sbi->dev_lock:             0              0           0.00           0.00           0.00           0.00              6              6           1.88          76.89          95.09          15.85
                       &sbi->extent_lock:             0              0           0.00           0.00           0.00           0.00              7         727476           0.65        6024.66      654575.55           0.90
                      &sbi->node_write-W:             0              0           0.00           0.00           0.00           0.00              3              8           2.61       37836.98       84086.71       10510.84
                      &sbi->node_write-R:             0              0           0.00           0.00           0.00           0.00              0           2215          28.39        7867.27      103587.50          46.77
                   &sbi->fsync_node_lock:             0              0           0.00           0.00           0.00           0.00              3           4429           0.52          17.26        3192.27           0.72
                           &sbi->cp_lock:             0              0           0.00           0.00           0.00           0.00              3             10           0.85           9.60          35.13           3.51
                           &sbi->cp_wait:             0              0           0.00           0.00           0.00           0.00              5             20           0.68         191.37         296.69          14.83
                      &sbi->umount_mutex:             0              0           0.00           0.00           0.00           0.00              1              1        3511.32        3511.32        3511.32        3511.32
```
