好的，我來詳細解釋這些 Node Exporter 的指標：

## CPU 相關指標

### node_cpu_guest_seconds_total
- 虛擬機 (Guest VM) 佔用 CPU 的總時間（秒）
- 當你的系統是 hypervisor（如 KVM）時，這個值記錄虛擬機使用 CPU 的時間
- 在 Mac 或一般 PC 上通常為 0，因為沒有運行虛擬機

### node_cpu_seconds_total
- CPU 在各種狀態下花費的總時間（秒）
- 包含多個 mode 標籤：idle（閒置）、user（用戶態）、system（內核態）、iowait（等待 I/O）、irq（中斷處理）等
- 這是最核心的 CPU 使用率計算基礎

## 磁碟 Discard/TRIM 相關指標

### node_disk_discard_time_seconds_total
- 執行 discard（TRIM）操作所花費的總時間（秒）
- TRIM 是 SSD 告訴硬碟哪些數據塊不再使用，可以清理的操作
- 主要用於 SSD 性能優化

### node_disk_discarded_sectors_total
- 成功 discard 掉的磁碟扇區總數
- 1 個 sector 通常是 512 bytes
- 可以看出 SSD 清理了多少空間

### node_disk_discards_completed_total
- 完成的 discard 操作次數
- 統計成功執行的 TRIM 命令數量

### node_disk_discards_merged_total
- 被合併的 discard 請求數量
- Linux kernel 會將相鄰的 discard 請求合併以提高效率
- 類似讀寫請求的合併優化

## 磁碟 Flush 相關指標

### node_disk_flush_requests_time_seconds_total
- 執行 flush（刷新緩存到磁碟）操作的總時間（秒）
- flush 是強制將緩存中的數據寫入實體磁碟
- 保證數據持久化的重要操作

### node_disk_flush_requests_total
- flush 請求的總次數
- 頻繁 flush 表示有很多需要確保寫入的數據（如數據庫事務）

## 磁碟資訊與狀態

### node_disk_info
- 磁碟的靜態資訊
- 包含 device（設備名）、major/minor（設備號）等標籤
- 用於識別和區分不同的磁碟設備

### node_disk_io_now
- **當前正在進行的 I/O 操作數量**
- 即時指標，不是累積值
- 可以看出磁碟當下是否繁忙

### node_disk_io_time_seconds_total
- 磁碟處於活躍狀態（至少有一個 I/O 操作）的總時間（秒）
- 不考慮並發 I/O，只要有 I/O 就計時
- 用於計算磁碟使用率 (disk utilization)

### node_disk_io_time_weighted_seconds_total
- 加權的 I/O 時間總和（秒）
- 考慮了 I/O 請求的等待隊列深度
- 如果有 3 個 I/O 同時進行 1 秒，這個值會增加 3 秒
- 用於計算平均 I/O 等待時間

## 磁碟讀取相關指標

### node_disk_read_bytes_total
- 從磁碟讀取的總字節數
- 直接反映讀取的數據量
- 用於計算讀取吞吐量 (read throughput)

### node_disk_read_time_seconds_total
- 所有讀取操作花費的總時間（秒）
- 包含等待時間和實際讀取時間
- 用於計算平均讀取延遲

### node_disk_reads_completed_total
- 完成的讀取操作總次數
- 統計讀取 I/O 操作的數量
- 用於計算 IOPS (每秒 I/O 操作數)

### node_disk_reads_merged_total
- 被合併的讀取請求數量
- Linux kernel 會將相鄰的讀取請求合併成一個大請求
- 減少磁碟尋道時間，提高效率

## 磁碟寫入相關指標

### node_disk_write_time_seconds_total
- 所有寫入操作花費的總時間（秒）
- 包含等待時間和實際寫入時間
- 用於計算平均寫入延遲

### node_disk_written_bytes_total（你沒列但相關）
- 寫入磁碟的總字節數
- 對應 read_bytes_total 的寫入版本

### node_disk_writes_completed_total（你沒列但相關）
- 完成的寫入操作總次數

### node_disk_writes_merged_total（你沒列但相關）
- 被合併的寫入請求數量

## 這些指標的常見用途

1. **計算 CPU 使用率**：使用 `node_cpu_seconds_total` 各 mode 的比例
2. **計算磁碟 IOPS**：用 `reads_completed_total` 和 `writes_completed_total` 的變化率
3. **計算磁碟吞吐量**：用 `read_bytes_total` 和 `written_bytes_total` 的變化率
4. **計算磁碟使用率**：用 `node_disk_io_time_seconds_total` 除以時間
5. **計算平均延遲**：用 `read_time_seconds_total` 除以 `reads_completed_total`
6. **監控 SSD 健康**：觀察 discard 相關指標是否正常

這些都是累積型計數器 (counter)，需要計算變化率才有實際意義，通常使用 Prometheus 的 `rate()` 或 `irate()` 函數。