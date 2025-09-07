- - -
# 1. Compression and Encryption Tools in Linux

## 1.1 `tar` (Tape Archive — bundles files/directories together)

```bash
# Bundles 3 files together into a file called "firsttar.tar"
# -c create, -v verbose, -f write to file
tar -cvf firsttar.tar script1.sh script2.sh script3.sh

# View contents: -t list contents
tar -tvf firsttar.tar

# Extract: -x extract
tar -xvf firsttar.tar
```

## 1.2 `xz` (Compress .tar or large files)

```bash
# Compress
xz file.txt

# Decompress
xz -d file.txt.xz
```

## 1.3 7zip (Compression with encryption)

```bash
sudo apt install p7zip-full

# Compress
7z a archive.7z /path/to/target

# Decompress
7z x archive.7z
```

## 1.4 `bz` (bzip2)

```bash
# Compress
bzip2 file.txt

# Decompress
bunzip2 file.txt.bz2

tar -xvjf archive.tar.bz2
```

## 1.5 `gunzip` / `gzip` (most common)

```bash
# Compress
gzip file.txt

# Decompress
gunzip file.txt.gz

tar -xvzf archive.tar.gz
```
- - -
