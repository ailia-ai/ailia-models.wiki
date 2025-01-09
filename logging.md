gcsのダウンロード数のロギング

```
gcloud storage buckets add-iam-policy-binding gs://ailia-models-log --member=group:cloud-storage-analytics@google.com --role=roles/storage.objectCreator
gcloud storage buckets update gs://ailia-models --log-bucket=gs://ailia-models-log
```

https://cloud.google.com/storage/docs/access-logs?hl=ja#command-line

ログの解析

https://zenn.dev/nekoshita/articles/5730d79bc39a20
