# Analysis-of-the-Disk-Structure-using-Sleuth-Kit
# NAME: BHUVANESH S
# DATE: 26/11/2026
## AIM:
To analyze the disk structure of a given disk image using Sleuth Kit tools in Kali Linux.

## REQUIREMENTS
- **Operating System**: Windows 10/11 or Kali Linux
- **Tools**:  
  - [The Sleuth Kit for Windows](https://sleuthkit.org/)  
  - Optional GUI: [Autopsy Forensic Browser](https://www.autopsy.com/)
- **Test Data**: Disk image file (`disk.dd`, `disk.img`, `.E01`)

## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Disk] --> B[mmls - Partition Analysis]
    B --> C[fsstat - File System Metadata]
    C --> D[fls - File Listing]
    D --> E[icat - File Recovery]
    E --> F[Recovered Data / Metadata Report]
```
## DESIGN STEPS:
### Step 1:
- Obtain or create a disk image file (e.g., disk.dd) to analyze.
- Open the terminal in Kali Linux.

### Step 2:
Use Sleuth Kit tools like:
 - mmls → Examine the partition layout.
 - fsstat → View file system details.
 - fls → Get file listing.
 - icat → Recover files using inode numbers.
### Step 3:
Interpret the output to understand:
 - Partition table layout
 - File system metadata (block size, creation time, etc.)
 - Deleted and allocated files
 - Inode-based file recovery

## PROGRAM:
Sleuth Kit Disk Analysis Commands
### Partition Analysis
```bash
mmls disk.dd
```
### File System Metadata
```bash
fsstat -o 2048 disk.dd
```
### File Listing
```bash
fls -o 2048 disk.dd
```
### File Recovery
```bash
icat -o 2048 disk.dd 4 > recovered_file.txt
```
- Recovers the file associated with inode 4.
## SAMPLE WORKFLOW (Windows)
```bash
# Step 1: View partitions
mmls.exe C:\forensics\disk.dd

# Step 2: View file system details
fsstat.exe -o 2048 C:\forensics\disk.dd

# Step 3: List files
fls.exe -r -o 2048 C:\forensics\disk.dd

# Step 4: Recover a file
icat.exe -o 2048 C:\forensics\disk.dd 6 > C:\forensics\image.jpg
```
## OUTPUT:
Disk Structure Analysis Results
<img width="625" height="410" alt="image" src="https://github.com/user-attachments/assets/250d00d5-cfc6-470a-8f66-d46722cc6fda" />

<img width="518" height="461" alt="image" src="https://github.com/user-attachments/assets/25e5eec6-1552-40ef-9927-7672a84a6f92" />

<img width="637" height="462" alt="image" src="https://github.com/user-attachments/assets/d404ec13-1111-43f6-ba2a-bb6f6bd861b5" />

<img width="637" height="458" alt="image" src="https://github.com/user-attachments/assets/8f45cd9b-31ba-4b23-8919-87874dd3bdeb" />

<img width="629" height="456" alt="image" src="https://github.com/user-attachments/assets/bb5649a3-f70d-4c6c-b68c-517ea5b8dd3a" />

<img width="529" height="442" alt="image" src="https://github.com/user-attachments/assets/227b42d0-987a-472d-ba99-933cb885b362" />

<img width="487" height="451" alt="image" src="https://github.com/user-attachments/assets/6b362635-331b-4556-bcca-c4b078503d08" />

<img width="422" height="450" alt="image" src="https://github.com/user-attachments/assets/0897286a-ba81-46c1-a7ed-99360107c2d2" />

<img width="423" height="217" alt="image" src="https://github.com/user-attachments/assets/bd9b136d-29cb-4660-adb2-42ce6d7971be" />


## RESULT:
The analysis was performed successfully using Sleuth Kit, and the disk structure was understood in detail.
