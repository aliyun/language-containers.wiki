# Use language docker images

## Naming convention of language images

`${repository}/${language}:${version}-${os_version}`

* `${repository}`: `anolis-registry.cn-zhangjiakou.cr.aliyuncs.com/openanolis`
* `${language}`: `python`/`node`/`golang`
* `${version}`: for instance, `3.11.1`
* `${os_version}`: for instance, `8.6` (OpenAnolis 8.6)

## List of language images

| language | address     | arch          | os            |
|----------|-------------|---------------|---------------|
| python   | anolis-registry.cn-zhangjiakou.cr.aliyuncs.com/openanolis/python:3.11.1-8.6 | amd64,arm64   | anolis |
|          | -           | amd64,arm64   | alinux        |
| node     | anolis-registry.cn-zhangjiakou.cr.aliyuncs.com/openanolis/node:16.17.1-nslt-8.6 | amd64,arm64   | anolis        |
|          | -           | amd64,arm64   | alinux        |
| golang   | anolis-registry.cn-zhangjiakou.cr.aliyuncs.com/openanolis/golang:1.19.4-8.6 | amd64,arm64   | anolis        |
|          | -           | amd64,arm64   | alinux        |
