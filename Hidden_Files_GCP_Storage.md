# Reveal Hidden Files in Google Storage

## Lab Overview

- **Platform:** Google Cloud Platform (GCP)
- **Difficulty:** Beginner
- **Focus:** Storage enumeration, public object exposure, password cracking
- **Lab:** [Pwned Labs](https://app.pwnedlabs.io/labs/reveal-hidden-files-in-google-storage)

## Key Concepts

- Bucket enumeration and object access are independent permissions.
- Denied bucket listing does not prevent access to publicly readable objects.
- HTML comments can disclose cloud infrastructure.
- Predictable backup filenames increase data exposure risk.
- Weak archive passwords are susceptible to offline cracking.

## Attack Path

```mermaid
flowchart TD
    A[Website Reconnaissance] --> B[Discover GCP Storage Bucket]
    B --> C[Bucket Listing Denied]
    C --> D[Object Discovery with FFUF]
    D --> E[Download Encrypted Backup]
    E --> F[Generate Wordlist with CeWL]
    F --> G[Extract Hash with 7z2john]
    G --> H[Password Recovery with Hashcat]
    H --> I[Customer PII Exposure]

    style C fill:#b45309,color:#fff
    style I fill:#b91c1c,color:#fff
```## Attack Path

```text
Website Reconnaissance
        |
        v
GCP Bucket Discovery
        |
        v
Bucket Listing Denied
        |
        v
FFUF Object Discovery
        |
        v
Download Backup Archive
        |
        v
CeWL Wordlist Generation
        |
        v
7z2john Hash Extraction
        |
        v
Hashcat Password Recovery
        |
        v
Customer PII Exposure
```

## GCP Commands

| Command | Purpose |
|---|---|
| `gcloud auth login` | Authenticate to GCP |
| `gsutil ls gs://BUCKET/` | Enumerate objects |
| `gsutil stat gs://BUCKET/FILE` | Retrieve object metadata |
| `gsutil cp gs://BUCKET/FILE .` | Download object |

## IAM Permissions

| Permission | Purpose |
|---|---|
| `storage.buckets.get` | Retrieve bucket metadata |
| `storage.buckets.list` | Enumerate buckets |
| `storage.objects.list` | Enumerate objects |
| `storage.objects.get` | Read/download objects |

## Tools

| Tool | Purpose |
|---|---|
| FFUF | Discover hidden files |
| CeWL | Generate website-specific wordlists |
| 7z2john | Extract archive hash |
| Hashcat | Offline password cracking |

## Hashcat Notes

- Hash mode `11600` = 7-Zip
- Attack mode `0` = Dictionary attack
- Remove the `filename:` prefix from 7z2john output
  for Hashcat compatibility.
- `--show` displays recovered passwords.
- Default Linux potfile location:

  `~/.local/share/hashcat/hashcat.potfile`

## MITRE ATT&CK

| Technique | Description |
|---|---|
| T1594 | Search Victim-Owned Websites |
| T1619 | Cloud Storage Object Discovery |
| T1530 | Data from Cloud Storage |
| T1110.002 | Password Cracking |

## Security Findings

- Cloud infrastructure disclosed in HTML comments.
- Public and private files stored within the same bucket.
- Publicly readable backup archive.
- Weak archive encryption password.
- Exposure of customer PII.

## Defensive Recommendations

- Separate public and private storage buckets.
- Enforce Public Access Prevention on private buckets.
- Implement least-privilege IAM permissions.
- Review `allUsers` and `allAuthenticatedUsers` permissions.
- Monitor sensitive object access and IAM changes.
- Use strong archive encryption passwords.

> **Key Takeaway:** Preventing bucket enumeration does not
> prevent unauthorized access to publicly readable objects.
