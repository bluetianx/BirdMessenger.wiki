# BirdMessenger

A .NET client for resumable tus uploads and HTTP downloads. 青鸟是支持断点上传与下载的 .NET 客户端。

## 4.1.0-beta · Resumable downloads / 断点下载

[NuGet](https://www.nuget.org/packages/BirdMessenger/4.1.0-beta) · [GitHub pre-release and packages](https://github.com/bluetianx/BirdMessenger/releases/tag/v4.1.0-beta) · [English guide](https://github.com/bluetianx/BirdMessenger/blob/v4.1.0-beta/docs/doc_eng.md#tusdownloadasync) · [中文文档](https://github.com/bluetianx/BirdMessenger/blob/v4.1.0-beta/docs/doc_zh.md#tusdownloadasync) · [Demo](https://github.com/bluetianx/BirdMessenger/blob/v4.1.0-beta/samples/demo/Program.cs)

```sh
dotnet add package BirdMessenger --version 4.1.0-beta
```

Use `HttpClient.TusDownloadAsync` or `TusClient.TusDownloadAsync` with a URL that serves files over HTTP GET. To resume, save the checkpoint from `OnProgressAsync`, keep the corresponding partial file and pass the checkpoint as `ResumeFrom`. The server must return a matching strong ETag and the entire remaining byte range in a single 206 response.

下载地址必须支持 HTTP GET。需要续传时，保存进度回调中的断点以及对应的临时文件。重新打开临时文件后，将断点赋给 `ResumeFrom`。续传要求服务端返回相同的强 ETag，并在一次 206 响应中提供剩余的全部字节。没有强 ETag 时，可以从头下载。

## 4.0.0 · Stable / 稳定版

[NuGet](https://www.nuget.org/packages/BirdMessenger/4.0.0) · [Release notes](https://github.com/bluetianx/BirdMessenger/releases/tag/v4.0.0) · [English guide](https://github.com/bluetianx/BirdMessenger/blob/ch4.0/docs/doc_eng.md) · [中文文档](https://github.com/bluetianx/BirdMessenger/blob/ch4.0/docs/doc_zh.md)

```sh
dotnet add package BirdMessenger --version 4.0.0
```

## Previous versions / 历史版本

| Version | English | 中文 |
| --- | --- | --- |
| 3.x | [English](https://github.com/bluetianx/BirdMessenger/blob/ch3.0/docs/doc_eng.md) | [中文文档](https://github.com/bluetianx/BirdMessenger/blob/ch3.0/docs/doc_zh.md) |
| 2.x | [English](https://github.com/bluetianx/BirdMessenger/blob/v2.2.0/docs/doc_eng.md) | [中文文档](https://github.com/bluetianx/BirdMessenger/blob/v2.2.0/docs/doc_zh.md) |
| 1.x | [English](https://github.com/bluetianx/BirdMessenger/wiki/English-Doc) | [中文文档](https://github.com/bluetianx/BirdMessenger/wiki/%E4%B8%AD%E6%96%87%E6%96%87%E6%A1%A3) |
