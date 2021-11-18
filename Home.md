# Prism: Redshift Spectrum Streaming Loader

Prism is a scalable streaming loader for Amazon Redshift Spectrum.
It loads S3 objects (JSONL format) into Spectrum in Parquet format continuously.

The best feature of Prism is that it transparently merges Parquet files.
By this feature, query time becomes x3-x5 faster compared to unmerged Parquet.

## Documents
- [Prism Architecture (Japanese)](Architecture)
- [Prism Metadata Tables (Japanese)](MetadataTables)
