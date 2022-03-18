## Original (queue / 1 by 1)
1. Check for any module updates
2. If some, for each module with an update available, add it to the download queue
3. Download all updates in queue one by one (`A`..., `B`..., `C`...)
4. Install all updates in queue one by one

<br>

## OpenAsar (parallel)
1. Check for any module updates
2. If some, for each module with an update available:
    1. Start downloading now
    2. Once downloaded, install now

<br>

## Advantages
- Updating is overall 2-4x faster
- Size of code is halved (lines + bytes)