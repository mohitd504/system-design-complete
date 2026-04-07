# Storage Types: Block, Object, and File Storage

## Overview

There are three fundamental types of storage in computing, each suited for different use cases:

| Type | Analogy | Use Case | Examples |
|------|---------|---------|---------|
| Block Storage | Raw hard drive | Databases, VMs | AWS EBS, GCP Persistent Disk |
| File Storage | NAS / shared folders | Shared file systems | AWS EFS, NFS, HDFS |
| Object Storage | Infinite S3 bucket | Images, videos, backups | AWS S3, GCS, Azure Blob |

---

## Block Storage

Block storage divides data into fixed-size **blocks** and stores them individually. The operating system treats block storage like a raw disk — it can be formatted with any filesystem.

```
Physical disk (or virtual equivalent):
  Block 0: [raw bytes]
  Block 1: [raw bytes]
  Block 2: [raw bytes]
  ...

OS mounts it, creates filesystem (ext4, NTFS, etc.)
Application sees: /dev/sda1 → files and directories
```

### Characteristics
- **Low latency**: Direct access to raw blocks (microseconds)
- **High IOPS**: Optimized for random read/write (critical for databases)
- **Fixed to one host**: Usually attached to a single EC2/VM at a time
- **No metadata awareness**: Storage doesn't know what's in the blocks

### Use Cases
- Database storage (PostgreSQL, MySQL on EBS)
- VM boot disks
- High-performance computing

### AWS Example: EBS (Elastic Block Store)
```
EC2 instance
  └── EBS Volume (gp3, 1TB, 3000 IOPS)
       └── ext4 filesystem
            └── PostgreSQL data directory
```

---

## File Storage (NAS / NFS)

File storage presents data as a **hierarchical file system** accessible over a network protocol. Multiple servers can mount the same filesystem simultaneously.

```
File Server (NFS/SMB)
  /data/
    /uploads/
      image1.jpg
      image2.jpg
    /exports/
      report.pdf
    /config/
      settings.json

Multiple app servers can all read/write to /data/
```

### Characteristics
- **Shared access**: Multiple hosts can access simultaneously
- **Hierarchical**: Standard directories and files
- **Higher latency than block**: Network protocol overhead
- **Easy to use**: Works like a normal filesystem

### Use Cases
- Shared configuration files
- CMS media uploads accessed by multiple web servers
- Machine learning training data
- Home directories in enterprise

### AWS Example: EFS (Elastic File System)
```
App Server 1 ─┐
App Server 2 ─┼──► EFS (/mnt/efs) ← all servers see same files
App Server 3 ─┘
```

---

## Object Storage

Object storage stores data as flat **objects** with unique keys and metadata. No hierarchy (though you can simulate folders with key prefixes). Accessible over HTTP APIs.

```
Bucket: my-company-images
  Key: users/alice/avatar.jpg    → binary data + metadata
  Key: products/laptop-001.jpg  → binary data + metadata
  Key: backups/2024/01/db.sql.gz → binary data + metadata

Access via:
  GET https://my-company-images.s3.amazonaws.com/users/alice/avatar.jpg
```

### Characteristics
- **Infinite scale**: Virtually unlimited capacity
- **High durability**: S3 = 11 nines (99.999999999%) durability (replicated across 3 AZs)
- **HTTP access**: No mounting required; accessed via REST API
- **Cheap**: Much cheaper per GB than block storage
- **Eventually consistent** (in some regions/modes)
- **Immutable objects**: Can't edit in-place; must replace entire object
- **No random writes**: Not suitable for databases

### Use Cases
- User-uploaded media (images, videos, audio)
- Static website hosting
- Data lake / analytics raw storage
- Backup and archival
- Software artifacts / build outputs
- Log storage

### AWS Example: S3

```python
import boto3

s3 = boto3.client('s3')

# Upload
s3.upload_file('local-photo.jpg', 'my-bucket', 'users/alice/photo.jpg')

# Download
s3.download_file('my-bucket', 'users/alice/photo.jpg', 'local-copy.jpg')

# Generate presigned URL (temporary access for user)
url = s3.generate_presigned_url(
    'get_object',
    Params={'Bucket': 'my-bucket', 'Key': 'users/alice/photo.jpg'},
    ExpiresIn=3600  # 1 hour
)
# User can access this URL directly without AWS credentials

# List objects
response = s3.list_objects_v2(Bucket='my-bucket', Prefix='users/alice/')
for obj in response['Contents']:
    print(obj['Key'], obj['Size'])
```

### S3 Storage Classes (Cost Optimization)
```
S3 Standard:           Hot data, frequent access         ($0.023/GB/month)
S3 Standard-IA:        Infrequent access                ($0.0125/GB/month)
S3 Intelligent-Tiering: Auto-moves between tiers         (variable)
S3 Glacier:            Archive, retrieval in minutes     ($0.004/GB/month)
S3 Glacier Deep Archive: Long-term, 12-48hr retrieval   ($0.00099/GB/month)
```

**Lifecycle policies:**
```json
{
  "Rules": [{
    "Status": "Enabled",
    "Transitions": [
      {"Days": 30, "StorageClass": "STANDARD_IA"},
      {"Days": 90, "StorageClass": "GLACIER"}
    ],
    "Expiration": {"Days": 365}
  }]
}
```

---

## Comparison

| Feature | Block | File | Object |
|---------|-------|------|--------|
| Access method | Low-level I/O | File system (NFS/SMB) | HTTP REST API |
| Sharing | Single host | Multiple hosts | Any host, globally |
| Performance | Highest | Medium | Lower (network) |
| Scalability | Limited (disk size) | Medium | Virtually unlimited |
| Cost | Highest | Medium | Lowest |
| Random writes | ✅ Excellent | ✅ Good | ❌ Not suitable |
| Streaming large files | ❌ | ✅ | ✅ |
| Global distribution | ❌ | ❌ | ✅ (with CDN) |
| Use with databases | ✅ | Possible | ❌ |

---

## Choosing the Right Storage

```
Is it a database (random reads/writes)?
  → Block Storage (EBS)

Is it shared files between multiple servers?
  → File Storage (EFS/NFS)

Is it user media (photos, videos, documents)?
  → Object Storage (S3) + CDN

Is it backup or archival data?
  → Object Storage (S3 Glacier)

Is it a static website?
  → Object Storage (S3 static hosting)
```

---

## Key Takeaways

1. **Block storage** = high-performance, low-latency, for databases and VMs
2. **File storage** = shared filesystem for multiple servers, good for configuration and shared data
3. **Object storage** = infinitely scalable, HTTP-accessible, perfect for media/backup/data lakes
4. **S3 is the default** for most cloud applications for storing any files that don't need random writes
5. **Combine storage types**: Block for DB, Object for user media, File for shared config
